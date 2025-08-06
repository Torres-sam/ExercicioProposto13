# 🧭 Identificador de Quadrante - C#

Este projeto é um exercício simples em C# que recebe as coordenadas de um ponto (X, Y) e determina sua localização no plano cartesiano: em qual quadrante, eixo ou se está na origem.

## 💡 Descrição

O programa lê dois valores do tipo `double` separados por espaço e imprime uma das seguintes saídas:

- `Q1`, `Q2`, `Q3`, `Q4` → Se o ponto estiver em um dos quadrantes do plano cartesiano.
- `Eixo X` ou `Eixo Y` → Se o ponto estiver exatamente sobre um dos eixos.
- `Origem` → Se o ponto estiver na origem (0, 0).

### 🔎 Exemplo de entrada/saída:

**Entrada:**
-7.0 0.0

**Saída:**
Eixo X

## 🧠 Conceitos praticados

- Leitura e divisão de strings com `Split()`
- Conversão de valores usando `double.Parse` com `CultureInfo.InvariantCulture`
- Estruturas condicionais (`if/else`)
- Lógica matemática aplicada a coordenadas
