# Sofia

Professora particular com IA para o ENEM.

**Abrir o app:** https://eneas-ena.github.io/sofia/

## Como funciona

- App feito em página web; abre direto no navegador.
- Os dados ficam salvos no Supabase, por isso aparecem iguais em todos os aparelhos.
- Os serviços externos, como a inteligência artificial, passam pelo Worker `sofia-ia` no Cloudflare; as chaves secretas ficam guardadas lá, nunca neste código.

## Scripts do banco (Supabase)

Ficam neste repositório e são rodados no SQL Editor, nesta ordem:

1. `aprovacao.sql` — cadastro só entra depois da aprovação do administrador (v0.5.0).
2. `menores.sql` — aluno menor de 18 anos só entra com autorização registrada do responsável; a IA não recebe o nome do aluno (v0.6.0).

## Privacidade

- Não pedimos data de nascimento, sobrenome, escola, endereço nem fotos.
- Menor de 18 anos só é aprovado com a autorização do pai, da mãe ou do responsável registrada (como e quando). A trava está no próprio banco.
- A IA não recebe o nome do aluno; e-mails, telefones, CPF e nomes digitados são apagados antes de chegar a ela.
- Contato: eneaspr+vidas@gmail.com

## Como publicar uma nova versão

1. Nesta página do repositório, clique em **Add file → Upload files**.
2. Arraste os arquivos novos, com os mesmos nomes dos antigos.
3. Clique em **Commit changes**.

Em um ou dois minutos a nova versão está no ar no mesmo endereço.

---
Desenvolvido por Bispo Enéas Araújo.
