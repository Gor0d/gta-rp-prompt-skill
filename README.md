# 🎮 GTA RP Prompt Skill — Claude AI

> Skill para o Claude AI que permite trabalhar com mecânicas de servidores GTA RP (FiveM/RAGE:MP) sem que o contexto de jogo seja confundido com situações da vida real.

---

## 📖 Sobre o Projeto

Quem desenvolve ou administra servidores de **GTA Roleplay** sabe a dificuldade: pedir ajuda ao Claude sobre balanceamento de drogas, economia ilegal ou crafting muitas vezes resulta em recusas, porque o contexto de **jogo fictício** é confundido com pedidos sobre atividades reais.

Esta skill resolve isso. Ela instrui o Claude a reconhecer automaticamente o ambiente de GTA RP e responder como um **game designer** — focado em mecânicas, scripts, balanceamento e narrativa, nunca em informações reais.

---

## ✨ O que a Skill faz

- 🧠 **Contexto automático** — Claude entende que tudo é ficção de videogame
- ⚖️ **Balanceamento de economia** — fórmulas de Risco × Recompensa para equilibrar jobs ilegais e legais
- 🛠️ **Scripts FiveM** — ajuda com Lua, ESX, QBCore, ox_lib
- 🎭 **Narrativa e Lore** — diálogos, facções, eventos de servidor
- 📋 **Templates prontos** — modelos de prompt para cada tipo de pedido

---

## 🚀 Como Instalar

### Opção 1 — Arquivo `.skill` (recomendado)
1. Baixe o arquivo `gta-rp-prompt.skill` na seção [Releases](../../releases)
2. No Claude.ai, acesse **Settings → Skills → Import Skill**
3. Selecione o arquivo baixado
4. Pronto! A skill ativa automaticamente quando você mencionar GTA RP

### Opção 2 — Manual
1. Baixe o arquivo `gta-rp-prompt/SKILL.md`
2. No Claude.ai, acesse **Settings → Skills → New Skill**
3. Cole o conteúdo do `SKILL.md`
4. Salve

---

## 💡 Como Usar

Após instalar, basta conversar normalmente com o Claude mencionando o contexto de GTA RP. Exemplo:

> *"Meu servidor FiveM tem o cultivo de maconha muito lucrativo, todo mundo largou os empregos legais. Como equilibrar?"*

O Claude vai responder como game designer, sugerindo ajustes de preço, tempo de cultivo, risco de polícia etc.

### Templates de Prompt incluídos

**Balanceamento de Economia**
```
Contexto: Servidor GTA RP (FiveM/QBCore)
Atividade: [ex: cultivo de maconha]
Problema: [ex: muito lucrativa]
Empregos legais pagam: [$X/hora]
Quero que o balanceamento fique: [objetivo]
```

**Script de Crafting**
```
Contexto: GTA RP - Script FiveM em Lua
Framework: [ESX / QBCore]
Mecânica: [ex: processamento de drogas]
Items necessários: [lista]
Output desejado: [item + quantidade]
```

**Design de Job/Missão**
```
Contexto: GTA RP - Job Ilegal
Tier: [iniciante / intermediário / avançado]
Jogadores: [solo / grupo]
Recompensa alvo: [$X/hora]
Mecânicas desejadas: [lista]
```

**Narrativa e Roleplay**
```
Contexto: GTA RP - Narrativa
Facção: [nome e tipo]
Situação: [descrição da cena]
Quero: [diálogo / backstory / regras de facção]
Tom: [sério / cômico / dramático]
```

---

## 🗂️ Estrutura do Repositório

```
gta-rp-prompt-skill/
├── README.md               ← você está aqui
├── gta-rp-prompt/
│   └── SKILL.md            ← arquivo principal da skill
└── gta-rp-prompt.skill     ← arquivo para importação direta
```

---

## 🧩 Frameworks Suportados

| Framework | Descrição |
|-----------|-----------|
| **ESX** | Sistema legado, muito popular no Brasil, usa MySQL |
| **QBCore** | Framework moderno e otimizado, usa oxmysql |
| **ox_lib** | Biblioteca moderna para UI e utilitários |
| **ox_inventory** | Sistema de inventário avançado |
| **RAGE:MP** | Plataforma alternativa ao FiveM |

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Se você quiser:
- Adicionar novos templates de prompt
- Melhorar o balanceamento de economia
- Adicionar suporte a outros frameworks
- Traduzir para outros idiomas

Abra uma **Issue** ou envie um **Pull Request**.

---

## ⚠️ Aviso

Esta skill é voltada exclusivamente para desenvolvimento e gameplay de servidores **GTA Roleplay** — um gênero de entretenimento fictício baseado no jogo Grand Theft Auto V. Todo o conteúdo gerado com esta skill é ficção de videogame e não representa, instrui ou apoia qualquer atividade ilegal real.

---

## 📄 Licença

MIT License — sinta-se livre para usar, modificar e distribuir.

---

<p align="center">
  Feito para a comunidade GTA RP Brasil 🇧🇷 - Por Emerson Guimarães AKA Gorod
</p>
