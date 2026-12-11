# MedCheck

MedCheck é um sistema especialista para diagnóstico médico preliminar que usa o ``SWI-Prolog`` como motor de inferência. O usuário seleciona os sintomas que está sentindo e o sistema devolve uma lista ordenada das doenças mais prováveis, com grau de confiança, nível de urgência, especialista recomendado e precauções.
A base de conhecimento vem de um dataset público do Kaggle com **41 doenças** e **131 sintomas**. Uma camada em ``Python`` carrega os dados e expõe uma ``API REST`` com ``Flask``, consumida por uma interface web em ``React`` e ``TypeScript``.

Projeto final de disciplina — Faculdade de Computação, UFPA.

> ⚠️ Projeto educativo. O MedCheck não substitui uma consulta médica.

## 🔧 Tecnologias Principais

**Motor de inferência**
- **SWI-Prolog** – Regras de diagnóstico e base de conhecimento

**Back-end**
- **Flask** – API REST
- **PySwip** – Ponte entre Python e Prolog
- **Flask-CORS** – Liberação de acesso para o front-end

**Front-end**
- **React** – Interface gráfica
- **TypeScript** – Tipagem estática
- **Vite** – Build e servidor de desenvolvimento
- **Tailwind CSS** – Estilização
- **shadcn/ui** – Componentes de interface

## 🧠 Como o diagnóstico funciona

Ao iniciar, a API lê os CSVs do dataset e os insere como fatos no Prolog com `assertz`. Não há treinamento: o diagnóstico é feito só por regras lógicas.

1. **Sintoma obrigatório** – se a doença tem um sintoma principal que não foi marcado, ela é descartada.
2. **Contraindicação** – um sintoma marcado que não combina com a doença a elimina.
3. **Pontuação ponderada** – cada sintoma tem peso de 1 a 7; a confiança é a soma dos pesos que batem dividida pela soma dos pesos da doença.
4. **Ranking** – todas as doenças são avaliadas com `findall`, ordenadas e cortadas no limite pedido.
5. **Urgência** – a confiança vira `urgent` (70 ou mais), `moderate` (40 a 69) ou `low`.
6. **Especialista** – a categoria da doença indica o médico a procurar, com clínico geral como padrão.

```
api/src/
├── diagnosis.pl       Ponto de entrada e recomendação de especialista
├── inference.pl       Regras de filtro, pontuação, ranking e urgência
├── knowledge_base.pl  Categorias, sintomas obrigatórios e contraindicações
└── dynamics.pl        Fatos dinâmicos preenchidos a partir do dataset
```

## 📸 Interface

### Início
![Início](docs/screenshots/01-inicio.png)

### Seleção de sintomas
Os sintomas aparecem em ordem de peso clínico, com busca e contagem dos selecionados.

![Seleção de sintomas](docs/screenshots/02-sintomas.png)

### Resultado
Diagnóstico mais provável com confiança, sintomas que levaram a ele, descrição, precauções e outros diagnósticos possíveis.

![Resultado](docs/screenshots/03-resultado.png)

## 🔌 API

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/symptoms` | Lista os sintomas e seus pesos |
| `GET` | `/api/diseases` | Lista as doenças da base |
| `POST` | `/api/diagnose` | Recebe `{ "symptoms": [...], "limit": 5 }` e devolve as doenças ordenadas |

## ▶️ Como rodar

**Pré-requisitos:** SWI-Prolog, Python 3.9+ e Bun

**1. Rode a API**
```bash
cd api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
A API fica disponível em ``http://localhost:8080``

**2. Rode o front-end**
```bash
cd client
bun install
bun dev
```
A aplicação fica disponível em ``http://localhost:5173``

## 📚 Dataset

[Disease Symptom Prediction](https://www.kaggle.com/datasets/itachi9604/disease-symptom-description-dataset) — Kaggle.
