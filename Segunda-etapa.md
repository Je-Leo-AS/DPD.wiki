---

# Processo que Atualiza Matriz de Confusão

Após o cálculo das potências, a última fileira da matriz de potência é copiada para a primeira fileira da matriz de confusão. Esse processo se repete continuamente, reciclando os valores armazenados.

### Código do Processo:

```vhdl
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
```

### Funcionamento:

1. **Reset**: Quando o sinal de `reset` está ativo, a matriz de confusão é inicializada com valores nulos (onde as partes real e imaginária são definidas como `0`).
   
2. **Atualização**: A cada ciclo de clock (detectado pela borda de subida de `clk`), a matriz de confusão é atualizada:
   - Os elementos da matriz são deslocados, com a última fileira movida para a primeira.
   - A última fileira da matriz de potência (`power_matrix`) é copiada para a primeira posição da matriz de confusão (`confusion_matrix_temp(0)`), reciclando os valores ao longo do tempo.

3. **Loop**: O loop `FOR` percorre a matriz de confusão, deslocando os valores armazenados de modo que cada linha recebe os valores da linha anterior.

### Resultado:

Este processo contínuo mantém a matriz de confusão atualizada, usando como base a última fileira da matriz de potência para reciclar os valores.

---