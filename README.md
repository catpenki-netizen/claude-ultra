# Ultra Adaptativo

Uma skill independente para Claude que ajusta o trabalho à pergunta. Ela orienta o Claude a responder direto quando os dados bastam e a investigar quando um erro pode ter várias causas.

**[Baixar a skill para o Claude](./ultra-adaptativo.zip)** · [Ler o SKILL.md](./ultra-adaptativo/SKILL.md) · [Usar no Claude Code](#claude-code)

## Experimente

Depois de ativar a skill, escreva **“Use Ultra Adaptativo”** antes do pedido para chamá-la pelo nome. Deixe o modo por conta do Claude ou indique uma preferência.

| Pedido | O que esperar |
| --- | --- |
| “Quanto é 25% de 160? Só o número.” | **Rápido** · `40` |
| “PNG ou JPEG para um ícone com fundo transparente?” | **Equilibrado** · PNG, porque preserva a transparência do ícone. |
| “Depois de renascer, meu personagem ganha pontos em dobro. O registro mostra um contato e dois eventos. Como descubro a causa?” | **Profundo** · Conferir se o evento antigo continua conectado e testar a pontuação antes e depois de renascer. |

Você também pode pedir **“Modo profundo. Resuma a conclusão em duas linhas.”** A skill separa o cuidado da verificação do tamanho da resposta.

## Instalação no Claude

1. Baixe [ultra-adaptativo.zip](./ultra-adaptativo.zip). Mantenha esse arquivo compactado.
2. No Claude, abra **Personalizar → Habilidades → + → Criar habilidade** e escolha a opção de upload.
3. Envie o arquivo e ative **ultra-adaptativo** na lista. Se a opção estiver indisponível, confira os [requisitos de habilidades do Claude](https://support.claude.com/pt/articles/12512180-usar-habilidades-no-claude).

O ZIP contém apenas `ultra-adaptativo/SKILL.md`. Se você baixou o repositório inteiro, extraia o pacote externo primeiro. Para editar a skill, altere o Markdown e [compacte novamente a pasta](https://support.claude.com/pt/articles/12512198-como-criar-competencias-personalizadas).

## Claude Code

Para usar o controle de esforço nativo, copie as três pastas dentro de [claude-code](./claude-code/) para `.claude/skills/` no seu projeto. Cada pasta deve ficar diretamente em `.claude/skills/`, por exemplo `.claude/skills/ultra-rapido/SKILL.md`.

O Claude Code pode selecionar um perfil pela descrição. Para escolher manualmente, use um destes comandos seguido do pedido.

| Comando | `effort` | Exemplo de uso |
| --- | --- | --- |
| `/ultra-rapido` | `low` | Converter uma lista em JSON. |
| `/ultra-equilibrado` | `medium` | Corrigir o cálculo da média para uma lista vazia e testar. |
| `/ultra-profundo` | `high` | Investigar por que um teste falha apenas quando roda em paralelo. |

Esses perfis são exclusivos do [Claude Code](https://code.claude.com/docs/en/skills). O nível vale até o fim do turno em que o perfil for usado, sujeito ao modelo, aos limites da organização e à [configuração de esforço](https://code.claude.com/docs/en/model-config#adjust-effort-level).

## Limites

No chat, a skill orienta a extensão da resposta e o uso de ferramentas. A ativação automática depende do Claude. Carregar as instruções também consome contexto, então a economia de tokens varia. A skill não altera assinatura, cota ou limite de mensagens.
