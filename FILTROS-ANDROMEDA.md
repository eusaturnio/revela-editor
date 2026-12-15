# Filmes Andromeda

> **Removida na versão 2.15.** A aba saiu porque nenhum destes filmes tinha um par de foto original e editada para conferir. Este arquivo fica como histórico, e as tabelas continuam no histórico do git.

Aba de filmes medidos (versão 2.8). Cada filtro é uma tabela de cor 3D (3D LUT) tirada da coleção HaldCLUT de simulação de filmes, a mesma usada no RawTherapee, no G'MIC e no darktable, em vez de valores de ajuste montados no olho.

## Origem e licença

- Tabelas: coleção "HaldCLUT Presets", com filmes de Pat David, em https://github.com/NatronGitHub/clut
- Licença das tabelas: Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/
- Os autores contam que as tabelas foram feitas para se aproximar de cada filme a partir de referências reais e de outros trabalhos, ajustadas a olho, e não medidas em laboratório. Ainda assim, por serem tabelas 3D completas, elas captam a forma como cada filme mexe em cada cor, o que valores simples de temperatura e saturação não conseguem.
- Os nomes dos filmes só dizem qual estoque cada tabela tenta imitar. O projeto não tem relação com as marcas e não é endossado por elas.

## O que mudou em relação ao original (exigido pela CC BY-SA)

- As tabelas originais têm 64³ pontos (HaldCLUT nível 8). Aqui elas foram reamostradas para 25³ pontos, com interpolação trilinear. A diferença média para o original é de cerca de 0,3 nível de 255.
- Os dados foram gravados como diferenças entre pontos vizinhos e compactados com deflate dentro do index.html. O app os decodifica no próprio aparelho.
- Os dados das tabelas dentro do index.html (a constante ANDZ) continuam sob a CC BY-SA 4.0, e quem reaproveitá-los deve manter este crédito e a mesma licença. O restante do código do app não muda de licença por causa disso.

## Filmes incluídos

| Revela | Arquivo original |
|---|---|
| Portra 400 | negative_new/kodak_portra_400.png |
| Portra 160 | negative_new/kodak_portra_160.png |
| Portra 800 | negative_new/kodak_portra_800.png |
| Portra 400 UC | negative_old/kodak_portra_400_uc.png |
| Elite Color 200 | negative_color/kodak_elite_color_200.png |
| Kodachrome 64 | colorslide/kodak_kodachrome_64.png |
| Ektachrome 100VS | colorslide/kodak_ektachrome_100_vs.png |
| Pro 400H | negative_new/fuji_400h.png |
| Pro 160C | negative_new/fuji_160c.png |
| Pro 800Z | negative_new/fuji_800z.png |
| Superia 200 | negative_color/fuji_superia_200.png |
| Superia 400 | negative_old/fuji_superia_400.png |
| Superia X-tra 800 | negative_color/fuji_superia_x-tra_800.png |
| Reala 100 | negative_color/fuji_superia_reala_100.png |
| Velvia 50 | colorslide/fuji_velvia_50.png |
| Provia 100F | colorslide/fuji_provia_100f.png |
| Astia 100F | colorslide/fuji_astia_100f.png |
| FP-100C | instant_pro/fuji_fp-100c.png |
| Vista 200 | negative_color/agfa_vista_200.png |
| Ultra Color 100 | negative_color/agfa_ultra_color_100.png |
| Polaroid 669 | instant_pro/polaroid_669.png |
| Polaroid 690 | instant_pro/polaroid_690.png |
| Tri-X 400 | negative_new/kodak_tri-x_400.png |
| HP5 Plus | negative_new/fuji_ilford_hp5.png |
| T-Max 3200 | negative_new/kodak_tmax_3200.png |

Ficaram de fora o Polaroid PX-70 e o Time Zero vencido, que deixam a foto inteira amarela no nível 100.

## Conferência

Todos foram aplicados no nível 100 a um retrato real com luz de restaurante, para conferir a pele e os brancos. Portra, Pro 400H, Superia, Reala, Kodachrome e FP-100C mantêm a pele natural e os brancos limpos. Velvia 50 e Ultra Color 100 puxam a pele para o vermelho, como os filmes de verdade, e Polaroid 690 amarela os brancos.

As famílias (Quentes, Desbotados, Vivas) vêm da medição de cada tabela: cor de um cinza médio, mudança média de saturação, contraste e quanto o preto sobe.
