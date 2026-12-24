# Skills de concorrentes

[Read in English](README.en.md)

Três skills para o Claude pesquisar concorrentes no Brasil e ajudar você a decidir. Quando a evidência é fraca, elas se recusam a concluir e mostram como conseguir a que falta.

| Skill | Pergunta que responde | Entrega |
|---|---|---|
| [achar-concorrentes](skills/pt/achar-concorrentes/SKILL.md) | Contra quem eu compito de verdade? | Mapa com rivais, planilha, WhatsApp e "não resolver" |
| [fichar-concorrentes](skills/pt/fichar-concorrentes/SKILL.md) | O que eles prometem e quanto custam? | Fichas comparáveis, com preço em real, link e data |
| [ouvir-clientes](skills/pt/ouvir-clientes/SKILL.md) | Do que os clientes deles sentem falta? | Falas com fonte e a decisão, ou a recusa |

Cada uma funciona sozinha. Em sequência, uma lê o que a anterior gravou.

## Três decisões possíveis

- **Validar:** seguir, mudar ou parar.
- **Posicionar:** para quem, contra quem e com qual diferença.
- **Construir:** o que atacar primeiro e o que ignorar.

Cada decisão exige um mínimo de evidência, descrito na [régua](skills/pt/ouvir-clientes/references/regua-de-decisao.md).

## Instalar

No Claude Code, copie as três pastas de `skills/pt/` para `~/.claude/skills/` (no Windows, `C:\Users\seu-usuario\.claude\skills\`) e abra uma sessão nova. No aplicativo do Claude, compacte cada pasta em `.zip` e envie nas configurações, na área de skills. Instale só um idioma, para as skills não disputarem o mesmo pedido.

## Usar

> Quero validar um app de agenda para salões pequenos. Ache os concorrentes, faça as fichas e ouça os clientes deles.

Tenha à mão de 20 a 30 avaliações dos rivais para colar. Reclame Aqui, Capterra e Google Play costumam bloquear a leitura automática, e sem essas falas a resposta mais provável é "ainda não dá para decidir".

## Exemplos

Empresas e fontes reais, lidas em 24/12/2026. O produto de cada caso é inventado.

| Exemplo | Decisão | O que saiu |
|---|---|---|
| [Conta Azul](exemplos/conta-azul/decisao.md) | Construir | Recusou: nenhuma necessidade se repetiu o bastante |
| [Hotmart](exemplos/hotmart/decisao.md) | Posicionar | Recusou: rivais já prometem as diferenças declaradas |
| [Trinks](exemplos/trinks/decisao.md) | Validar | Decidiu: seguir para o próximo teste. 13 pessoas pedem um lembrete que saia sozinho |

A Trinks também parou na recusa na primeira rodada, só com busca. Decidiu depois da leitura de avaliações do Google Play e de comentários do YouTube num navegador. As outras duas ainda não passaram por essa etapa. Preços mudam: confira nos links antes de usar.

## Limites

- É pesquisa de mesa. Ela prepara conversas com clientes, não as substitui.
- Os mínimos da régua são práticos, não estatísticos.
- Este projeto não tem ligação com as empresas citadas.

## Licença

[MIT](LICENSE). Veja também os [créditos](CREDITOS.md).
