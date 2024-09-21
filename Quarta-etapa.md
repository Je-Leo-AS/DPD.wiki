---

# Soma dos Valores das Matrizes de Multiplicação

Nesta etapa, ocorre a soma dos elementos das matrizes de multiplicação resultantes das operações anteriores. O cálculo é realizado de maneira síncrona, sendo atualizado a cada ciclo de clock.

### Código do Processo:

```vhdl
sum_process : PROCESS(clk, reset)
    VARIABLE vsum : complex_number;
BEGIN
    sum_matrix_elements(multiplic, vsum);
    U_signal_out <= vsum;
END PROCESS;
```

Neste processo, a soma dos elementos da matriz de multiplicação é calculada e armazenada na variável `vsum`. O resultado final é atribuído ao sinal de saída `U_signal_out`.

### Procedimento `sum_matrix_elements()`:

O procedimento `sum_matrix_elements()` realiza a soma de todos os elementos da matriz de multiplicação, levando em consideração as partes reais e imaginárias de cada número complexo.

```vhdl
PROCEDURE sum_matrix_elements(matrix : IN Array_signals_multip; signal_result : OUT complex_number) IS
    VARIABLE result : complex_number := (reall => 0, imag => 0);
BEGIN
    -- Inicializa o resultado
    result.reall := 0;
    result.imag := 0;

    -- Loop pelos sinais usados
    FOR i IN matrix'RANGE LOOP
        -- Loop pelos graus do polinômio
        FOR j IN matrix(i)'RANGE LOOP
            -- Soma as partes reais e imaginárias
            result.reall := result.reall + matrix(i)(j).reall;
            result.imag := result.imag + matrix(i)(j).imag;
        END LOOP;
    END LOOP;

    -- Atribui o resultado ao sinal de saída
    signal_result := result;
END PROCEDURE;
```

### Funcionamento:

1. **Inicialização**: O procedimento começa inicializando a variável `result` com valores zero para as partes real e imaginária.

2. **Soma dos Elementos**: O processo percorre a matriz `matrix` (que contém os resultados das multiplicações) em dois níveis de laços:
   - O primeiro laço (`i`) itera sobre os sinais usados.
   - O segundo laço (`j`) percorre os graus do polinômio.
   
   Durante cada iteração, as partes reais e imaginárias de cada elemento da matriz são somadas às respectivas partes da variável `result`.

3. **Resultado Final**: Após percorrer todos os elementos da matriz, o valor acumulado em `result` é atribuído à variável `signal_result`, que contém o resultado da soma dos elementos da matriz de multiplicação.

### Resultado:

A cada ciclo de clock, o processo soma os valores da matriz de multiplicação e gera um único valor complexo, que é atribuído ao sinal de saída `U_signal_out`. Esse processo garante que os valores multiplicados sejam somados de forma sincrônica, proporcionando a saída correta em cada batida do clock.

---

Se precisar de mais informações ou ajustes, estou por aqui!sum_matrix_elements(multiplic, vsum);
		U_signal_out <= vsum;
    	END PROCESS;

	PROCEDURE sum_matrix_elements(matrix : IN Array_signals_multip; signal_result : OUT complex_number) IS
	variable result : complex_number := (reall => 0, imag => 0);
	BEGIN
		-- Inicializa o resultado
		result.reall := 0;
		result.imag := 0;

		-- Loop pelos sinais usados
		FOR i IN matrix'RANGE LOOP
			-- Loop pelos graus do polin�mio
			FOR j IN matrix(i)'RANGE LOOP
				-- Soma as partes reais e imagin�rias
				result.reall := result.reall + matrix(i)(j).reall;
				result.imag := result.imag + matrix(i)(j).imag;
			END LOOP;
		END LOOP;
		signal_result := result;
	END PROCEDURE;
