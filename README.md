# Lab 04 – Guias curvos (bends) retangulares

Capacitação em Projeto de Dispositivos Fotônicos Integrados – Prof. Adolfo Herbster

Estudo de perdas em curvas de 90° de um guia strip de Si (450 × 220 nm) imerso em SiO2,
em λ = 1550 nm, usando o Ansys Lumerical MODE (solvers FDE e varFDTD).

## Conteúdo
- `parte_A_FDE/` – análise modal (FDE): modos do guia reto e curvo, overlap,
  varredura do raio de 1 a 10 µm e análise da orientação da curvatura.
- `parte_B_varFDTD/` – propagação (varFDTD): curva circular (TE0 e TM0)
  e comparação entre as curvas circular, Euler e Bézier.
- `figuras/` – gráficos e mapas de campo.
- `relatorio/` – relatório completo.

## Como rodar
Abra um arquivo novo no Lumerical MODE, abra o script `.lsf` no Script File Editor
e clique em Run. O script monta a simulação do zero.

## Principais resultados
- TE0: perda dominada pelo descasamento modal; η concorda com os valores de referência
  da aula (0,9919 em R = 2 µm e 0,9988 em R = 5 µm).
- TM0: perdas cerca de uma ordem de grandeza maiores, por ser menos confinado.
- A curva de Bézier teve a menor perda nas duas polarizações.
