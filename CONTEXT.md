# 🎲 RPG TRACKER — Contexto do Projeto

## Visão Geral

**RPG Tracker** é uma aplicação web para gerenciamento de sessões de RPG de mesa (estilo D&D — Dungeons & Dragons). A aplicação funciona como uma **mesa virtual** onde o **Mestre (DM / Game Master)** tem controle total da sessão e os **Jogadores (Players)** têm ações limitadas ao seu próprio personagem.

O projeto é um **Single Page Application (SPA)** construído com **HTML + CSS + JavaScript puro (vanilla)**, sem frameworks ou dependências externas. Os dados são persistidos via **localStorage** do navegador.

---

## Arquitetura Atual

### Stack Tecnológica
- **Frontend**: HTML5, CSS3, JavaScript ES6+
- **Persistência**: localStorage (JSON serializado)
- **Estrutura**: Arquivo único (`index.html`) com CSS e JS embutidos
- **Renderização**: Manipulação direta do DOM via template literals (`innerHTML`)

### Estrutura de Dados Atual

```javascript
// Array de jogadores (máximo 6 slots)
let jogadores = [
  {
    nome: "Nome do Jogador",  // string — editável via contenteditable
    classe: "Classe",          // string — editável via contenteditable
    vida: 100,                 // number — HP atual
    vidaMax: 100,              // number — HP máximo
    mana: 100,                 // number — Mana atual
    manaMax: 100,              // number — Mana máximo
    img: null                  // string|null — imagem base64 (avatar)
  },
  // ... ou null para slots vazios
]
```

### Funcionalidades Implementadas
1. **Adicionar jogador** em slots vazios (clique no slot)
2. **Remover jogador** (botão ❌)
3. **Upload de avatar** (clique no avatar circular, carrega imagem como base64)
4. **Editar nome e classe** (campos `contenteditable`)
5. **Controle de HP**: aumentar/diminuir vida em ±10, aumentar/diminuir vida máxima em ±10
6. **Controle de Mana**: aumentar/diminuir mana em ±10
7. **Barras visuais** de vida (verde) e mana (azul-esverdeado)
8. **Persistência** via localStorage

### Layout Atual
- Grid 2 colunas com cards de jogador
- Cada card tem: avatar, nome, classe, barra de vida, barra de mana, botões de controle
- Slots vazios mostram "➕ Slot vazio"
- Fundo cinza (`#ccc`), cards cinza-claro (`#d9e0e6`)

---

## Conceito do Projeto (Funcionalidades Planejadas)

### 👑 Papel: Mestre (DM / Game Master)
O Mestre é o **administrador da sessão**. Ele tem controle total sobre todos os elementos da mesa:

#### Ações do Mestre:
1. **Rolagem de dados de dano em outros players**
   - O Mestre pode rolar dados de dano e aplicar o resultado diretamente no HP de qualquer jogador
   - Tipos de dado: D3, D4, D6, D8, D10, D12, D20, D100
   - Modificadores: possibilidade de somar/subtrair bônus fixos ao resultado
   - Múltiplos dados: rolar "2D6 + 3", "1D20", etc.
   - O dano rolado pelo Mestre é **automaticamente subtraído do HP** do jogador alvo

2. **Controle de HP**
   - Controle total de vida (HP) de **todos os jogadores e monstros**
   - Aumentar, diminuir, curar ou zerar HP de qualquer entidade
   - Definir HP máximo de qualquer entidade
   - Aplicar dano em massa (a múltiplos alvos ao mesmo tempo, se necessário)

3. **Adição de Players**
   - Criar novos slots de jogador
   - Definir nome, classe, HP máximo, mana máxima iniciais
   - Remover jogadores da sessão
   - Editar qualquer atributo de qualquer jogador

4. **Ações típicas de Mestre de sessão convencional**
   - Controle de turnos / ordem de iniciativa
   - Rolar dados para NPCs e monstros
   - Aplicar condições/status (envenenado, atordoado, etc.)
   - Gerenciar encontros de combate
   - Notas da sessão / log de eventos
   - Pausar/retomar sessão

5. **Gerenciamento de Monstros**
   - Adicionar monstros à mesa (entidades com barra de vida **sem player conectado**)
   - Definir nome do monstro, HP, HP máximo
   - Monstros **não têm mana** (exceto se definido pelo Mestre)
   - Monstros podem ser removidos quando derrotados
   - Monstros são visualmente distintos dos jogadores (cor/ícone diferente)
   - O Mestre pode rolar dados de ataque/dano pelos monstros contra jogadores

### 🎮 Papel: Jogador (Player)
Os jogadores têm **ações limitadas** ao seu próprio personagem:

#### Ações do Jogador:
1. **Rolagem de Dados**
   - D3 (1-3)
   - D4 (1-4)
   - D6 (1-6)
   - D8 (1-8)
   - D10 (1-10)
   - D12 (1-12)
   - D20 (1-20) — o dado principal de D&D para checks e ataques
   - D100 (1-100) — dado percentual
   - Possibilidade de rolar múltiplos dados: "2D6", "3D8", etc.
   - Modificadores: "+2", "-1", etc.
   - **Resultado visível para todos** (Mestre e demais jogadores)

2. **Visualização do próprio personagem**
   - Ver seu HP, mana, nome, classe, avatar
   - **Não pode editar HP diretamente** (apenas o Mestre controla HP)

3. **Ações básicas de RPG**
   - Rolar check de habilidade (D20 + modificador)
   - Rolar dano de ataque (tipo do dado depende da arma/magia)
   - Rolar saving throw (D20 + modificador)

---

## Sistema de Dados (Dice Roller)

### Fórmula de Rolagem
A rolagem segue o padrão de notação de RPG:

```
[quantidade]D[faces] + [modificador]
```

**Exemplos:**
- `1D20` → rola 1 dado de 20 faces
- `2D6 + 3` → rola 2 dados de 6 faces e soma 3
- `1D4 - 1` → rola 1 dado de 4 faces e subtrai 1
- `3D8` → rola 3 dados de 8 faces e soma os resultados

### Tipos de Dado Suportados
| Dado | Faces | Uso Comum em D&D |
|------|-------|-------------------|
| D3   | 3     | Dano menor, efeitos |
| D4   | 4     | Adaga, dardo |
| D6   | 6     | Espada curta, bola de fogo |
| D8   | 8     | Espada longa, cura |
| D10  | 10    | Alabarda, eldritch blast |
| D12  | 12    | Machado grande |
| D20  | 20    | Ataques, checks, saves |
| D100 | 100   | Tabelas aleatórias |

### Lógica de Rolagem (JavaScript)

```javascript
function rolarDado(faces) {
  return Math.floor(Math.random() * faces) + 1;
}

function rolarMultiplos(quantidade, faces, modificador = 0) {
  let total = 0;
  let resultados = [];
  for (let i = 0; i < quantidade; i++) {
    let resultado = rolarDado(faces);
    resultados.push(resultado);
    total += resultado;
  }
  total += modificador;
  return { resultados, total, formula: `${quantidade}D${faces}${modificador >= 0 ? '+' : ''}${modificador}` };
}
```

---

## Estrutura de Dados Planejada

### Jogador (Player)
```javascript
{
  id: "uuid",               // identificador único
  tipo: "jogador",           // "jogador" | "monstro"
  nome: "Nome do Jogador",
  classe: "Guerreiro",       // classe do personagem (D&D)
  nivel: 1,                  // nível do personagem
  vida: 100,                 // HP atual
  vidaMax: 100,              // HP máximo
  mana: 50,                  // Mana atual
  manaMax: 50,               // Mana máxima
  ca: 15,                    // Classe de Armadura (Armor Class)
  img: null,                 // avatar (base64 ou URL)
  status: [],                // condições ativas: ["envenenado", "atordoado"]
  conectado: true,           // se o player está online na sessão
  corBorda: "#6aa56a"        // cor personalizada do card
}
```

### Monstro (Monster)
```javascript
{
  id: "uuid",
  tipo: "monstro",           // diferencia de jogador
  nome: "Goblin",
  vida: 30,
  vidaMax: 30,
  ca: 13,                    // Classe de Armadura
  img: null,                 // ícone do monstro (opcional)
  status: [],
  conectado: false,          // monstros NUNCA têm player conectado
  corBorda: "#c0392b"        // vermelho para monstros
}
```

### Sessão (Session State)
```javascript
{
  sessaoId: "uuid",
  nomeSessao: "A Masmorra do Dragão",
  mestre: "Nome do Mestre",
  jogadores: [],             // array de objetos Jogador
  monstros: [],              // array de objetos Monstro
  turnoAtual: 0,             // índice do turno atual na ordem de iniciativa
  ordemIniciativa: [],       // array de IDs ordenados por iniciativa
  logEventos: [],            // histórico de ações da sessão
  pausada: false,
  criadaEm: "2026-03-30T21:00:00",
  atualizadaEm: "2026-03-30T21:30:00"
}
```

### Log de Evento
```javascript
{
  timestamp: "2026-03-30T21:15:00",
  tipo: "rolagem" | "dano" | "cura" | "turno" | "status" | "sistema",
  autor: "Nome",             // quem realizou a ação
  descricao: "Gandalf rolou 1D20 e tirou 17",
  detalhes: {                // dados extras opcionais
    dado: "1D20",
    resultado: 17,
    alvo: "Goblin"
  }
}
```

---

## Regras de Negócio

### Permissões
| Ação | Mestre | Jogador |
|------|--------|---------|
| Rolar dados | ✅ Qualquer dado | ✅ Qualquer dado |
| Aplicar dano em outros | ✅ | ❌ |
| Editar próprio HP | ✅ | ❌ |
| Editar HP de outros | ✅ | ❌ |
| Adicionar jogador | ✅ | ❌ |
| Remover jogador | ✅ | ❌ |
| Adicionar monstro | ✅ | ❌ |
| Remover monstro | ✅ | ❌ |
| Controlar turnos | ✅ | ❌ |
| Aplicar status/condições | ✅ | ❌ |
| Ver todos os HPs | ✅ | ✅ (apenas ver) |
| Editar próprio nome/classe | ✅ | ✅ |
| Upload de avatar | ✅ | ✅ (próprio apenas) |

### Regras de HP
- HP nunca fica **abaixo de 0**
- HP nunca ultrapassa **HP máximo**
- HP máximo nunca fica **abaixo de 1**
- Quando HP chega a 0, o personagem está **inconsciente/derrotado**
- Cura não pode exceder HP máximo

### Regras de Mana
- Mana nunca fica **abaixo de 0**
- Mana nunca ultrapassa **Mana máxima**
- Monstros **não possuem mana** por padrão

### Regras de Dados
- Resultado mínimo de qualquer dado é **1**
- Resultado máximo é o **número de faces**
- D20 com resultado **20** = **Acerto Crítico (Critical Hit)** → dano é dobrado
- D20 com resultado **1** = **Falha Crítica (Critical Fail)** → falha automática
- Modificadores podem levar o total abaixo de 1 (mínimo bruto pode ser 0 ou negativo em D&D, dependendo da regra)

---

## Interface Visual (Design Guide)

### Paleta de Cores Sugerida
| Elemento | Cor | Hex |
|----------|-----|-----|
| Fundo principal | Cinza escuro | `#1a1a2e` |
| Card de jogador | Azul escuro | `#16213e` |
| Card de monstro | Vermelho escuro | `#3d0000` |
| Barra de vida | Verde | `#6aa56a` |
| Barra de mana | Azul | `#5f9ea0` |
| Texto principal | Branco | `#e0e0e0` |
| Acento / botões | Dourado | `#d4a017` |
| Slot vazio | Cinza | `#333` |
| Perigo / dano | Vermelho | `#e74c3c` |
| Cura | Verde claro | `#2ecc71` |

### Componentes Visuais
- **Card do Jogador**: avatar circular, nome, classe, barras de HP/Mana, botões de ação
- **Card do Monstro**: ícone/avatar, nome, barra de HP (sem mana), visual mais ameaçador
- **Dice Roller**: área para selecionar/rolar dados com animação
- **Log de Eventos**: feed lateral ou inferior com o histórico da sessão
- **Painel do Mestre**: controles extras visíveis apenas para o DM
- **Ordem de Iniciativa**: lista ordenada mostrando quem age primeiro

---

## Código-Fonte Atual (Referência Completa)

### `index.html` (arquivo único — 234 linhas)

O arquivo atual contém **tudo embutido** (HTML + CSS + JS):

**CSS (linhas 7-99):**
- Layout: `display: flex` para body, `display: grid` (2 colunas) para container
- Cards com `border-radius: 12px`, avatar circular (`border-radius: 50%`)
- Barras de vida/mana com overflow hidden e largura dinâmica via `style="width:X%"`

**JavaScript (linhas 106-231):**
- `jogadores`: array de 6 slots (null ou objeto jogador) persistido em localStorage
- `salvar()`: serializa para localStorage
- `adicionarJogador(i)`: cria jogador com valores padrão no slot i
- `removerJogador(i)`: anula o slot i
- `mudarVida(i, v)`: altera HP com clamp entre 0 e vidaMax
- `mudarVidaMax(i, v)`: altera HP máximo (mínimo 1)
- `mudarMana(i, v)`: altera mana com clamp entre 0 e manaMax
- `atualizarTexto(i, campo, valor)`: atualiza nome/classe via contenteditable
- `uploadImagem(i, input)`: converte imagem para base64 e salva
- `renderizar()`: reconstrói todo o HTML do container via innerHTML

**HTML (linhas 102-104):**
- Apenas um `<div id="container">` onde tudo é renderizado via JS

---

## Observações Técnicas

### Limitações Atuais
1. **Sem sistema de autenticação** — não distingue Mestre de Jogador
2. **Sem rolagem de dados** — funcionalidade ainda não implementada
3. **Sem monstros** — apenas slots de jogadores
4. **Sem log de eventos** — não há histórico de ações
5. **Sem controle de turnos** — não há sistema de iniciativa
6. **Sem multiplayer** — tudo roda local no mesmo navegador
7. **Imagens em base64 no localStorage** — pode estourar o limite de ~5MB
8. **Re-renderização completa** a cada mudança — ineficiente, perde foco de inputs
9. **Design básico** — visual funcional mas sem identidade de RPG/fantasia
10. **Valores fixos** de ±10 para alteração de HP/Mana — deveria ser personalizável

### Melhorias Sugeridas para Implementação
1. **Tela de login** com escolha de papel (Mestre ou Jogador)
2. **Sistema de dados** com seletor de dado e animação de rolagem
3. **Cards de monstro** separados dos jogadores
4. **Painel exclusivo do Mestre** com controles avançados
5. **Log de sessão** em tempo real
6. **Sistema de turnos** com ordem de iniciativa
7. **WebSocket ou Firebase** para multiplayer em tempo real
8. **Tema dark** com estética de RPG medieval/fantasia
9. **Inputs numéricos** para alteração de HP/Mana (em vez de botões fixos ±10)
10. **Responsividade** para uso em celular durante sessões presenciais

---

## Como a IA Deve Ajudar

Ao trabalhar neste projeto, a IA deve:

1. **Manter compatibilidade** com a estrutura atual (HTML + CSS + JS vanilla)
2. **Priorizar funcionalidade** sobre complexidade arquitetural
3. **Usar localStorage** para persistência (até que um backend seja implementado)
4. **Gerar código limpo e comentado** em português (nomes de variáveis e funções)
5. **Respeitar a hierarquia de papéis** (Mestre vs Jogador)
6. **Seguir as regras de D&D** para dados e mecânicas de combate
7. **Criar um visual imersivo** com tema de RPG/fantasia medieval
8. **Garantir responsividade** para uso em dispositivos móveis
9. **Documentar decisões de design** ao propor mudanças significativas
10. **Implementar incrementalmente** — não reescrever tudo de uma vez

---

## Glossário de Termos (RPG / D&D)

| Termo | Significado |
|-------|-------------|
| DM / Mestre | Dungeon Master — narrador e árbitro da sessão |
| Player / Jogador | Participante controlando um personagem |
| HP / Vida | Hit Points — pontos de vida do personagem |
| Mana | Pontos de magia / recursos de habilidades |
| CA (AC) | Classe de Armadura / Armor Class — defesa do personagem |
| D20 | Dado de 20 lados — usado para ataques e checks |
| Check | Teste de habilidade (rolagem D20 + modificador vs dificuldade) |
| Saving Throw | Teste de resistência contra efeitos |
| Critical Hit | Resultado 20 natural no D20 — sucesso especial |
| Critical Fail | Resultado 1 natural no D20 — falha especial |
| Iniciativa | Rolagem que determina ordem de ação em combate |
| NPC | Non-Player Character — personagem controlado pelo Mestre |
| Turno | A vez de um personagem agir no combate |
| Rodada | Todos os turnos de todos os personagens |
| Condição / Status | Efeito aplicado (envenenado, atordoado, cego, etc.) |
