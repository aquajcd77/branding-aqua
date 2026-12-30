# branding-aqua

Assets de branding do **Aqua** — projeto comum **AquaJCd77** de
**José Correia** e **Daniel Azevedo**: ícone, logo, imagens de login,
wallpapers e (quando extraído) o branding do instalador Calamares.

![Ícone Aqua](logo/icone-aqua.webp)

> **Estado honesto (2026-12-30): preparado localmente, ainda não publicado.**
> Este repositório foi montado localmente a partir dos assets já aprovados
> nas builds Aqua (origem exata de cada ficheiro em `ORIGENS.md`). Faz parte
> do plano de organização com repositórios separados por componente
> (org Aqua, GNOME primeiro), mas **ainda não foi publicado no GitHub**:
> o nome da organização está por escolher por José (o nome «Aqua» já está
> ocupado) e nenhuma build comum AquaJCd77 está fechada. Não há aqui ISOs
> nem links de download.

## Branding atual: só «Aqua»

Desde 2026-12-29, o ícone de todas as releases diz apenas **«Aqua»**
(sem JC) e o login também diz só «Aqua». O nome da linha comum continua
**AquaJCd77**; o que mudou foi a marca visível. Assets antigos com
«AquaJCd77» no desenho (ícone/login aprovados em 2026-12-27) **não** estão
aqui como atuais — foram deliberadamente excluídos.

Regras de identidade que estes assets seguem:

- Tema Aqua: evitar muitos tons vermelhos.
- Login simples, de cor simples, com imagem diferente do wallpaper do
  ambiente; o login para e espera (sem autologin nas builds principais).
- Wallpapers gerados em estilo macOS; wallpapers originais da Apple nunca
  entram numa ISO.
- pt-PT (língua, teclado e menus) desde o primeiro arranque.

## O que está aqui

| Pasta | Conteúdo |
|---|---|
| `logo/` | Ícone atual só «Aqua» (`icone-aqua.webp`, regra de 2026-12-29) e logo moderno (`logo-aqua-moderno.webp`) |
| `login/` | Imagens de login só «Aqua»: simples e a aprovada para o GNOME |
| `wallpapers/` | Os 12 wallpapers da coleção de 2026-12-27 + o wallpaper de Ano Novo 2027 (default da build GNOME mais recente) |
| `calamares/` | Estrutura do branding do Calamares — **ainda por extrair da ISO** (ver abaixo) |
| `ORIGENS.md` | Origem exata, tamanho e SHA256 de cada ficheiro |

## O que **não** está aqui (de propósito)

- ISOs, squashfs ou discos de prova — grandes e reproduzíveis, não são fonte.
- Variantes pessoais fora do projeto comum e projetos paralelos de cada autor.
- Dados pessoais, credenciais ou links de download.

## Prova e limites

- Os assets foram copiados sem alteração das fontes indicadas em
  `ORIGENS.md`; o SHA256 de cada cópia confere com o da fonte.
- Estes assets são os usados nas builds Aqua recentes, provadas sobretudo
  em QEMU; prova em QEMU não garante hardware real, e nenhuma build comum
  AquaJCd77 foi ainda fechada nem testada como tal.
- **`calamares/` ainda não contém o branding real**: nas fontes consultadas
  não havia ficheiros Calamares, por isso `calamares/branding.desc` é um
  exemplo marcado como tal, a substituir pela extração real da ISO.
  Não foi inventado como se tivesse sido extraído.

## Pendentes

- Escolher o nome da organização no GitHub (decisão de José) e só depois publicar.
- Extrair o branding Calamares real da ISO atual e substituir o exemplo.
- Confirmar se entram aqui também os wallpapers novos adicionados às builds
  mais recentes para lá dos 13 incluídos.
- Decidir a licença (ver abaixo).

## Licença

**Por decidir** por José Correia e Daniel Azevedo antes de qualquer
publicação. Até lá, nenhuma licença é concedida por este repositório e
não há ficheiro `LICENSE`.
