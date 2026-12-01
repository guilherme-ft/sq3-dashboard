# Ativar a versão 2 (login, rotina, pipeline review e inteligência)

Faça estes passos **antes** de aprovar o pull request. Sem eles, ninguém consegue entrar.

## 1. Ativar o login
Firebase Console → projeto **sq3-resultados** → **Authentication** → **Sign-in method**:
- Ative **Google**.
- Ative **E-mail/senha**.

## 2. Autorizar o endereço do site
**Authentication** → **Settings** → **Authorized domains** → **Add domain** → `guilherme-ft.github.io`

## 3. Publicar as regras de segurança
**Firestore Database** → **Regras** → apague o conteúdo atual, cole o arquivo `firestore.rules` deste repositório → **Publicar**.

> As regras novas exigem login. Publique-as e aprove o pull request no mesmo momento.

## 4. Primeiro acesso
1. Abra o dashboard e clique em **Entrar com Google** com `guilherme.freitas@zig.fun` (perfil master criado automaticamente).
2. Em **Equipe e acessos**, libere cada executivo (a lista "Executivos do mês sem login" ajuda).
   A senha provisória padrão é `1234guilindo`; cada pessoa é obrigada a trocar no primeiro acesso.

## Coleções novas no Firestore
| Coleção | Conteúdo |
|---|---|
| `sq3_users` | equipe, papéis (master/gestor/executivo) e status |
| `sq3_resultados` | resultados do mês de cada executivo (funil, MRR, One-Shot, forecast) |
| `sq3_deals` | casas em negociação, ganchos, histórico e cobranças |
| `sq3_rotina` | rotina diária |
| `sq3_semana` | reflexão semanal |
| `sq3_config` | listas dos formulários |
| `sq3_audit` | histórico de alterações (não pode ser editado nem apagado) |

As metas continuam em `sq3_kpi_mensal` e só master e gestores alteram.
