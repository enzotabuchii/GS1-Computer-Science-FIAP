## 1. Expressão algébrica da lâmpada externa (L)

A lâmpada externa deve acender quando estiver escuro (**E**) **E** houver movimento (**M**). Trata-se de uma operação lógica **AND**.

L = E * M

---

## 2. Expressão algébrica do alarme (A)

O alarme dispara se a porta for aberta (**P**) **OU** a janela for aberta (**J**), **E** o sistema estiver ativado (**S**). **OU** se o botão de emergência for pressionado (**B**), independentemente de qualquer outra condição.

A = ((P + J) * S) + B

---

## 3. Circuito lógico do alarme


![Circuito lógico do alarme](./Logico.png)

* **Porta OR**: Recebe as entradas $P$ e $J$ (saída intermediária: $P + J$).
* **Porta AND**: Recebe a saída da porta OR e a entrada $S$ (saída intermediária: $(P + J) \cdot S$).
* **Porta OR final**: Recebe a saída da porta AND e a entrada direta $B$ (saída final: $A = ((P + J) \cdot S) + B$).

---

## 4. Tabela-verdade do alarme

Com base na expressão A = ((P + J) * S) + B, a tabela preenchida com a coluna A é:

| P | J | S | B | A |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | **0** |
| 1 | 0 | 1 | 0 | **1** |
| 0 | 1 | 1 | 0 | **1** |
| 1 | 1 | 1 | 0 | **1** |
| 1 | 0 | 0 | 0 | **0** |
| 0 | 0 | 1 | 1 | **1** |

---

## 5. Modificação na lógica da porta e janela

Para que o alarme dispare apenas quando **apenas uma** das entradas (P ou J) estiver aberta (excluindo o caso em que ambas estão abertas simultaneamente), a porta **OR** deve ser substituída por uma porta **XOR (Ou Exclusivo)**.

* **Justificativa:** A porta XOR produz saída 1 apenas quando as entradas possuem valores diferentes (0 e 1, ou 1 e 0). Se ambas estiverem abertas (1 e 1), a saída da porta XOR será 0, impedindo o disparo do alarme conforme exigido pelo cliente.

---

## 6. Análise de segurança e melhorias

O sistema básico atende a requisitos simples, mas possui **vulnerabilidades críticas** de segurança:
* **Falta de redundância e criptografia:** Sensores com fio ou sem fio simples podem ser burlados, cortados ou clonados.
* **Ausência de sensores perimetrais:** O alarme só dispara após a invasão física (porta/janela aberta).

### Sugestões de melhorias:
* **Sensores de presença internos e câmeras com IA:** Adicionar sensores de movimento internos combinados com visão computacional para detectar intrusos antes que violem portas ou janelas.
* **Porta XOR para tamper (violação):** Utilizar portas XOR para monitorar o corte de fios dos sensores, disparando o alarme se o circuito for interrompido.
* **Bateria de backup (No-break):** Garantir que o sistema continue funcionando em caso de corte intencional de energia elétrica da residência.