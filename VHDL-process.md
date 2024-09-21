#Processo de potência

no primeiro ciclo de clock ocorre a chegada de um novo sinal e feito o calculo do seu modulo ao quadrado.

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

A função de power() esta definido em um arquivo package desta forma:

	FUNCTION power(A : complex_number) RETURN complex_number IS
		VARIABLE result : complex_number_overflow;
		VARIABLE modulo_power : overflow_integer := max_value + 1;
		VARIABLE modulo_square : overflow_integer;
	BEGIN
		modulo_square := ( A.reall * A.reall +  A.imag * A.imag ) / (2 ** n_bits_overflow);
		result.reall := A.reall * modulo_square;
		result.imag :=  A.imag  * modulo_square ;

		RETURN cast_to_limited(result);
	END FUNCTION;
E a função cast_to_limited() faz a readequação de numero em virgula fixa depois de uma multiplicação.
Esse processo se repete gerando uma matriz triangular da seguinte forma:


