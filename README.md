# Arquitetura — venda de ingressos para show de rock no Rio

![Diagrama de arquitetura](diagrams/architecture.png)

**Premissa:** 70 mil ingressos e ~5 milhões de pessoas no primeiro minuto. O estoque acaba em
segundos; o sistema tem que saber disso antes do usuário, e tem que ser justo com quem está no 3G.

Duas garantias guiam todo o desenho:

1. **Zero oversell** — ninguém compra um ingresso que não existe.
2. **Justiça sem banda** — estar no 5G não aumenta a chance de comprar.

Versão vetorial: [`diagrams/architecture.svg`](diagrams/architecture.svg).

## Como o desenho entrega as garantias

### 1. Borda — o primeiro funil
WAF, rate limit e anti-bot (fingerprint, prova de trabalho, CAPTCHA adaptativo) barram bot farm
antes de qualquer recurso caro. CDN serve estáticos e o mapa de assentos em cache read-only.

### 2. Sala de espera — a resposta à injustiça de rede
Quem chega antes da abertura recebe um **bilhete estável** (cookie assinado): 4 abas e refresh
continuam sendo um lugar na fila. Às 10h abre uma **janela de 10 minutos**; ao fim dela, a ordem é
**sorteada**, não a ordem de chegada. Quem tem 2 s de latência entra na mesma janela de quem tem
50 ms, então a chance é a mesma.

O `drain loop` não libera todo mundo de uma vez: emite **tokens de admissão** (JWT curto, uso
único) na taxa que o checkout e o PSP aguentam — 500 a 1.000/s, ajustada por AIMD conforme
latência e erro do downstream. A fila é o amortecedor; ela não é um erro, é o produto.

### 3. Checkout — só para admitidos
`Purchase API` é stateless e escala horizontalmente; valida o token, é idempotente e lê o mapa de
assentos do cache. O mapa pode estar velho, então a **reserva revalida** — quem chega depois vê
"sold out", não "erro".

### 4. Estoque — duas barreiras, zero oversell
- **1ª barreira (Redis):** script Lua `reserve/release` atômico por setor, com lease de 10 min.
  Absorve a corrida a custo de memória.
- **2ª barreira (Postgres):** ledger append-only com `CHECK (vendidos + reservados <= capacidade)`
  e escrita condicional. É a verdade durável.
- **Reconciliação:** compara Redis × Postgres e **alarma em desvio ≠ 0**. Divergência vira
  incidente, nunca ingresso fantasma.

Se o Redis de estoque cai, a admissão **pausa** (*fail-closed*): o sistema prefere não vender a
vender errado.

### 5. Pedido e pagamento
O pedido é máquina de estados (`RESERVED → PAYING → PAID → ISSUED`, com `EXPIRED`, `CANCELLED`,
`REFUNDED`). Evento durável vai para o outbox **antes** do ACK, então pedido pago tem RPO 0. O
webhook do PSP é idempotente por chave, com conciliação ativa para o webhook que se perde. O
ingresso (serial único + QR assinado) só nasce em `PAID`.

### 6. Operação
SLO, p99, taxa de admissão e profundidade de fila em painel; **alarme em `oversell > 0`**; kill
switch que pausa a admissão sem tocar pedidos pagos. Anti-fraude limita por CPF, conta, dispositivo
e cartão, com revisão pós-compra.

## Fila, mensageria e posição: três coisas diferentes

| O que | Onde vive | Por quê |
|---|---|---|
| **Posição do fã** | Redis sorted set, uma por evento | É estado consultável: `ZRANK` em O(log N), leitura em massa, score aleatório na janela |
| **Admissão** | Token de admissão + fila de checkout | Trabalho pendente de verdade: o *drain loop* publica na taxa que o downstream aguenta |
| **Eventos de pedido e pagamento** | Outbox → Kafka | Entrega durável e fan-out (e-mail, faturamento, antifraude, BI) |

Guardar a posição num broker (Kafka, SQS, Rabbit) parece natural e não é: fila de mensagem serve
para trabalho consumido uma vez, não para 300 mil clientes perguntando "qual é a minha posição".
Quem responde isso é o índice ordenado, não o broker.

## Quem cai e volta não perde o lugar

- A posição **não está na conexão HTTP**: está no bilhete assinado (cookie `HttpOnly`) e no
  servidor. F5, troca de aba, Wi-Fi caindo, celular trocando de rede → retoma a mesma posição.
- Posição via SSE com `Last-Event-ID`; se o stream não volta, fallback automático para polling.
- Depois de admitido, o token vale 10 min e é *bearer*: cair não zera a vez — a reserva só nasce
  no checkout.
- Token vencido sem compra → o fã volta para a fila com o **mesmo bilhete**, sem reiniciar a
  contagem.
- N abas, dois dispositivos e guia anônima da mesma conta = **um lugar só** (limite por identidade).

## Dimensionamento

| Grandeza | Conta | Resultado |
|---|---|---|
| Pico de entrada | 5 M em 60 s | ~83 k req/s, absorvidos por CDN + WAF + fila |
| Pedidos em voo | 1.000/s × 400 ms (Lei de Little) | ~400 concorrentes no checkout |
| Tempo de venda | 70 k ingressos ÷ ~2 por pedido ÷ 1.000/s | ~35 s de checkout útil |
| Gargalo real | PSP a 300 TPS | a admissão se ajusta a ele, não o contrário |

## Comportamento em falha

| Falha | Reação |
|---|---|
| Redis de estoque indisponível | admissão pausa; nada é vendido no escuro |
| PSP lento ou fora | fila drena mais devagar; reserva estendida com graça |
| Webhook duplicado/perdido | idempotência por chave + conciliação ativa |
| Reserva abandonada | TTL expira, estoque volta em < 30 s, fila é avisada |
| Bot farm com identidade real | limite por identidade + grafo de dispositivo + revisão pós-compra |
| Estoque esgotado | fila muda para `SOLD_OUT` — informa, não quebra |

## O que ficou de fora (de propósito)

- Revenda secundária e transferência de ingresso entre pessoas.
- Catálogo multi-evento / multi-tenant — aqui é o **dia da venda** de um evento.
- UX visual e mapa 3D do estádio.
- Provisionar para 5 M simultâneos: a fila existe justamente para não pagar por isso.

## Estrutura

```
diagrams/architecture.svg                      fonte do diagrama
diagrams/architecture.png                      export 2x para compartilhar
```
