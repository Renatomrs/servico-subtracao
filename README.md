# Microserviço de Subtração — Calculadora Distribuída (A3)

Microserviço **independente** que resolve **apenas a operação de subtração**. Faz
parte do sistema distribuído da Calculadora A3: roda no seu próprio container
Docker, em sua própria máquina, e se comunica com o servidor central por **HTTP**.

- **Porta:** `4002`
- **Endpoints:**
  - `GET /api/operar?a=NUMERO&b=NUMERO` → executa a subtração
  - `GET /api/health` → verificação de saúde

## Como rodar (Docker CLI)

```bash
git clone https://github.com/Renatomrs/servico-subtracao.git
cd servico-subtracao
docker build -t subtracao .
docker run -d --name subtracao -p 4002:4002 subtracao

docker ps              # confirmar que está rodando
hostname -I            # descobrir o IP desta máquina (informe ao servidor central)
```

## Testar

```bash
curl "http://localhost:4002/api/operar?a=10&b=5"
# {"servico":"subtracao","operacao":"−","a":10,"b":5,"resultado":5}
```

## Parar / religar (tolerância a falhas)

```bash
docker stop subtracao     # o servidor central passa a marcar este serviço como offline
docker start subtracao    # volta ao ar
```

> Sistema completo: https://github.com/Renatomrs/calculadora-distribuida
