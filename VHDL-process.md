---

# Processo de Potência

No primeiro ciclo de clock, ocorre a chegada de um novo sinal, e o cálculo do seu módulo ao quadrado é realizado.

### Código do Processo:

```vhdl
calcula_potencia_process : PROCESS (clk, reset)
    VARIABLE power_matrix_temp : Array_signals_powers := (OTHERS => (OTHERS => (reall => 0, imag => 0)));
BEGIN
    power_matrix <= power_matrix_temp;
    IF reset = '1' THEN
        power_matrix <= (OTHERS => (OTHERS => (reall => 0, imag => 0)));
    ELSIF rising_edge(clk) THEN
        FOR j IN n_polygnos_degree - 1 DOWNTO 1 LOOP
            power_matrix_temp(j) := power_matrix_temp(j - 1);
        END LOOP;
        power_matrix_temp(0)(0) := U_signal_in;
        FOR j IN n_polygnos_degree - 2 DOWNTO 0 LOOP
            power_matrix_temp(j)(j + 1) := power(power_matrix_temp(j)(j));
        END LOOP;
    END IF;
END PROCESS;
```

Neste processo, uma matriz `power_matrix_temp` armazena as potências do sinal de entrada `U_signal_in`. Quando um novo ciclo de clock ocorre (detectado pela borda de subida do sinal `clk`), a matriz de potência é deslocada e atualizada de acordo com o cálculo do módulo ao quadrado.

### Detalhes da Função `power()`:

A função `power()` utilizada neste processo está definida no arquivo de *package* da seguinte forma:

```vhdl
FUNCTION power(A : complex_number) RETURN complex_number IS
    VARIABLE result : complex_number_overflow;
    VARIABLE modulo_power : overflow_integer := max_value + 1;
    VARIABLE modulo_square : overflow_integer;
BEGIN
    modulo_square := ( A.reall * A.reall + A.imag * A.imag ) / (2 ** n_bits_overflow);
    result.reall := A.reall * modulo_square;
    result.imag := A.imag * modulo_square;

    RETURN cast_to_limited(result);
END FUNCTION;
```

Esta função calcula o quadrado do módulo do número complexo `A`, representado pelas partes `reall` (real) e `imag` (imaginária). O valor resultante é retornado após o ajuste para números em vírgula fixa.

### Função `cast_to_limited()`:

A função `cast_to_limited()` é responsável por readequar o número resultante da multiplicação no formato de número em vírgula fixa, garantindo que não ocorram excessos (overflow).

### Resultado:

Este processo é repetido ao longo dos ciclos de clock, gerando uma **matriz triangular** que armazena as potências dos sinais processados ao longo do tempo.

---

Se precisar de mais detalhes ou ajustes, estou à disposição!