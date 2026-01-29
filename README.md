# Sistema de Compra – C# Console

Projeto desenvolvido em **C# (.NET)** com foco em **lógica de programação**,  
boas práticas e **organização profissional de código**, evitando código  
concentrado no `Main`.

---

## Objetivo do Projeto
Simular um sistema de compra no console aplicando regras reais de negócio, como:
- Validação de dados do usuário
- Controle de acesso por idade
- Cálculo de descontos
- Diferentes formas de pagamento

Projeto criado com foco em **aprendizado prático** e **portfólio** para vagas de  
**estágio e desenvolvedor júnior**.

---

## Estrutura do Projeto

```text
CompraConsole
├── Enums
│   ├── TipoCliente.cs
│   └── FormaPagamento.cs
├── Models
│   └── Compra.cs
├── Services
│   └── CompraService.cs
├── Utils
│   └── Input.cs
└── Program.cs

```

## Conceitos Aplicados
- Conversão e validação de dados (`TryParse`)
- Operadores aritméticos, relacionais e lógicos
- Condicionais simples e encadeadas
- Operador ternário
- Estrutura `switch`
- Laços de repetição (`do while`)
- Uso de `Enums`
- Separação de responsabilidades
- Código limpo e organizado
