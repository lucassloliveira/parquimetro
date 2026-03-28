# 🅿️ Parquímetro

Aplicação web interativa que simula um parquímetro. O usuário insere um valor e a aplicação calcula automaticamente o tempo de permanência no estacionamento e o troco, se houver.

## 🖥️ Demo

> Insira o valor → clique em **Calcular** (ou pressione **Enter**) → veja o resultado instantaneamente.

## 📋 Tabela de Preços

| Valor inserido | Tempo de permanência |
|---|---|
| R$ 1,00 | 30 minutos |
| R$ 1,75 | 60 minutos |
| R$ 3,00 | 120 minutos (tempo máximo) |
| Abaixo de R$ 1,00 | Valor insuficiente |

## 📷 Preview

![Preview](assets/preview.png)

## ✨ Funcionalidades

- Cálculo automático do tempo com base no valor inserido
- Exibição do troco formatado em reais
- Validação de entrada (campo vazio ou valor negativo)
- Feedback visual com cores: verde para sucesso, vermelho para erro
- Suporte ao **Enter** do teclado para calcular
- Tabela de preços exibida na interface

## 🛠️ Tecnologias utilizadas

- **HTML5** — estrutura da aplicação
- **CSS3** — estilização com Flexbox
- **JavaScript** — lógica com Programação Orientada a Objetos (POO)

## 📂 Estrutura do Projeto

```
parquimetro/
├── index.html   # Interface da aplicação
├── scripts.js   # Lógica em POO (JavaScript)
└── styles.css   # Estilização
```

## 🧠 Conceitos aplicados

- **POO em JavaScript** — classe `Parquimetro` com atributos e métodos
- **Manipulação do DOM** — `document.getElementById`
- **Eventos** — `addEventListener` para suporte ao teclado
- **Validação de dados** — `isNaN` e `return` para interromper fluxo
- **CSS moderno** — variáveis, pseudo-classes e pseudo-elementos

## 🚀 Como executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/parquimetro.git
```
2. Abra o arquivo `index.html` no navegador.

Não é necessário instalar dependências.

## 📄 Licença

Este projeto foi desenvolvido para fins de estudo.
