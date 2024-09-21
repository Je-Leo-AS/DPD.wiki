Após ter sido calculado as potências, a ultima fileira da matriz de potência e copiada para a primeira fileira da matriz de confusão e assim esse processo 
e assim ela vai reciclando seus valores:

	att_matrix_process : PROCESS (clk, reset)
		VARIABLE confusion_matrix_temp : Array_signals_multip := (OTHERS => (OTHERS => (reall => 0, imag => 0)));
	BEGIN
		IF reset = '1' THEN
			confusion_matrix <= (OTHERS => (OTHERS => (reall => 0, imag => 0)));
		ELSIF rising_edge(clk) THEN
			confusion_matrix <= confusion_matrix_temp;
			FOR j IN n_signals_used - 1 DOWNTO 1 LOOP
				confusion_matrix_temp(j) := confusion_matrix_temp(j - 1);
			END LOOP;
			confusion_matrix_temp(0) := power_matrix(n_polygnos_degree - 1);
		END IF;
	END PROCESS;