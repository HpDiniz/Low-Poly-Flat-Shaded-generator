# GRID SPECIFICATION
## Sistema de Grade Modular — Quiosque Copacabana

**Versão:** 1.0  
**Status:** Especificação inicial aprovada

---

## 1. Unidade de medida e coordenadas

- 1 unidade no Blender/Godot = 1 metro.
- Cada célula lógica possui 1,0 m × 1,0 m.
- Eixo Y: vertical.
- Eixos X e Z: horizontais.
- Centro da célula: X = 0 e Z = 0.
- Limites horizontais da célula:
  - X: -0,5 até +0,5.
  - Z: -0,5 até +0,5.
- O posicionamento dos módulos deve respeitar o centro da célula.

## 2. Regra de encaixe modular

Todos os módulos adjacentes devem se encaixar sem frestas.

Esta regra se aplica a:

- Bancadas.
- Pisos.
- Calçadas.
- Paredes.
- Outras estruturas modulares.

Não são permitidos:
- Espaços visíveis entre módulos adjacentes.
- Desalinhamentos nas bordas.
- Sobreposições indevidas.
- Diferenças dimensionais que prejudiquem a continuidade.

As bordas de módulos vizinhos devem coincidir matematicamente.

## 3. Bancadas

As bancadas devem:

- Ocupar exatamente uma célula de 1,0 m × 1,0 m.
- Alcançar os limites horizontais da célula.
- Encostar completamente nas bancadas vizinhas.
- Não apresentar estreitamento que crie frestas entre módulos.
- Permitir combinações em linhas e agrupamentos.

A altura pode variar conforme a categoria da bancada.

## 4. Pisos e calçadas

Os módulos de piso e calçada devem:

- Ter ocupação lógica de uma célula de 1,0 m × 1,0 m.
- Manter continuidade perfeita entre superfícies adjacentes.
- Não apresentar frestas ou sobreposições indevidas.
- Permitir repetição em qualquer direção da grade.

## 5. Paredes

Os segmentos de parede devem:

- Ter ocupação lógica de uma célula.
- Alinhar-se perfeitamente com segmentos vizinhos.
- Manter continuidade estrutural sem frestas.
- Respeitar a altura definida para cada categoria.

Uma parede não precisa preencher fisicamente toda a área horizontal da célula. Sua espessura e geometria podem ser menores, desde que seu posicionamento e encaixe estejam corretos.

## 6. Ocupação lógica e geometria física

Cada asset deverá distinguir dois conceitos:

### grid_footprint

Representa a ocupação lógica do objeto na grade.

Exemplo:
- Bancada: 1 × 1 célula.
- Piso: 1 × 1 célula.
- Parede: 1 × 1 célula.

### mesh_bounds

Representa as dimensões físicas reais da geometria 3D.

O mesh_bounds não precisa preencher toda a célula. Entretanto, a geometria não pode ultrapassar os limites da ocupação atribuída, salvo quando uma exceção for explicitamente definida para aquele asset.

## 7. Posicionamento e rotação

- Os assets devem ser posicionados pelo centro da célula.
- O posicionamento deve permitir snap de 1 metro.
- As rotações permitidas na grade são incrementos de 90 graus.
- A origem dos objetos deve ser definida de maneira consistente para facilitar posicionamento e instanciação.

## 8. Componentes associados

Alguns componentes não ocupam uma célula independente.

Exemplo:
- Fogão embutido sobre uma bancada.
- Boca e grade do fogão.
- Outros acessórios integrados a móveis.

Esses componentes devem declarar sua associação ao asset principal.

O fogão embutido, por exemplo, compartilha a célula da bancada e não consome uma segunda célula.

## 9. Validação automática

O pipeline deverá validar:

1. Ocupação lógica declarada.
2. Dimensões e limites físicos da geometria.
3. Alinhamento com o centro da célula.
4. Compatibilidade com a grade de 1 metro.
5. Encaixe entre módulos adjacentes.
6. Ausência de frestas e sobreposições indevidas.
7. Rotação compatível com incrementos de 90 graus.

## 10. Princípio fundamental

Todos os assets devem ser projetados como peças de um sistema modular único.

A prioridade é garantir encaixe previsível, continuidade geométrica e reutilização dos modelos dentro do Godot.

Nenhum asset deve ser considerado aprovado apenas por sua aparência individual: ele também precisa funcionar corretamente dentro da grade modular.
