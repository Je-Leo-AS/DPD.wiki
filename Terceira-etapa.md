---

# Multiplicação

Nesta etapa, ocorre a multiplicação dos valores da matriz de confusão pelos seus respectivos coeficientes. Esse processo é assíncrono e individual, ou seja, cada elemento da matriz de confusão é multiplicado pelo coeficiente correspondente assim que um valor está disponível.

### Código do Processo:

```vhdl
generate_signals_used : FOR i IN confusion_matrix'RANGE GENERATE
    generate_polygons_used : FOR j IN confusion_matrix(i)'RANGE GENERATE
        multiplic(i)(j) <= multiplication(confusion_matrix(i)(j), coefficients(i * n_polygnos_degree + j));
    END GENERATE generate_polygons_used;
END GENERATE generate_signals_used;
```

Neste bloco `GENERATE`, para cada elemento da matriz de confusão, ocorre a multiplicação pelo respectivo coeficiente. A multiplicação é aplicada de forma iterativa para cada posição `(i, j)` da matriz de confusão, usando os coeficientes calculados com base no índice.

### Função `multiplication()`:

A função `multiplication()` é responsável pela operação de multiplicação entre dois números complexos.

```vhdl
FUNCTION multiplication(A : complex_number; B : complex_number) RETURN complex_number IS
    VARIABLE result : complex_number_overflow;
BEGIN
    result.reall := A.reall * B.reall - A.imag * B.imag;
    result.imag := A.imag * B.reall + A.reall * B.imag;

    RETURN cast_to_limited(result);
END FUNCTION;
```

- **Multiplicação de Números Complexos**: A multiplicação segue a fórmula padrão para números complexos, onde:
  - A parte real do resultado é calculada como \( A_{\text{real}} \times B_{\text{real}} - A_{\text{imag}} \times B_{\text{imag}} \).
  - A parte imaginária do resultado é \( A_{\text{imag}} \times B_{\text{real}} + A_{\text{real}} \times B_{\text{imag}} \).

- **Cast para Números Limitados**: Após a multiplicação, a função `cast_to_limited()` é usada para ajustar o resultado ao formato adequado de números em vírgula fixa.

### Funcionamento:

- O processo de multiplicação é executado de forma assíncrona, onde cada elemento da matriz de confusão é multiplicado pelo coeficiente apropriado assim que os dados estão disponíveis.
- A multiplicação ocorre em paralelo para todos os elementos da matriz, otimizando o desempenho do processo.

---