# 📘 DOCUMENTO DE CASOS DE TESTE DE INTERFACE – IZZIORDER

**Módulo:** Menu / Cardápio  
**Tecnologia:** Playwright

---

## 1. INFORMAÇÕES GERAIS

- **Projeto:** IzziOrder – Sistema de Gestão de Restaurante
- **Módulo testado:** Cardápio  
- **Ferramenta:** Playwright


## 3. CASOS DE TESTE — ADICIONAR ITENS (POSITIVOS)

**Arquivo:** `add-item.spec.ts`

### CT-M001 — Adicionar Item com Dados Válidos  
**Tipo:** Positivo  
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.  

**Passos:**  
1. Clicar em **Adicionar Item**.  
2. Preencher **Nome**: `Pizza Teste`.  
3. Preencher **Descrição**: `Pizza de teste criada automaticamente`.  
4. Preencher **Preço**: `35.90`.  
5. Selecionar a primeira categoria disponível.  
6. Clicar em **Salvar**.  

**Resultado esperado:**  
- Item aparece na lista com nome `Pizza Teste` e preço `R$ 35,90`.

---

### CT-M002 — Adicionar Item com Preço Inteiro  
**Tipo:** Positivo  

**Passos:** 
1. Clicar em: **Adicionar Item**. 
1. Preencher **Nome**: `Água Mineral`.  
2. Preencher **Descrição**: `Água sem gás 500ml`.  
3. Preencher **Preço**: `4`.  
4. Selecionar categoria.  
5. Clicar em **Salvar**.  

**Resultado esperado:** Item aparece com preço `R$ 4,00`.

---

### CT-M003 — Adicionar Item com Preço Mínimo (R$ 0,01)  
**Tipo:** Positivo  

**Passos:**
1. Clicar em: **Adicionar Item**.  
1. Preencher **Nome**: `Item Promocional`.  
2. Preencher **Descrição**: `Item com preço simbólico`.  
3. Preencher **Preço**: `0.01`.  
4. Selecionar categoria.  
5. Clicar em **Salvar**.  

**Resultado esperado:** Item criado com preço `R$ 0,01`.

---

## 4. CASOS DE TESTE — ADICIONAR ITENS (NEGATIVOS)

**Arquivo:** `add-item-negative.spec.ts`

### CT-M004 — Nome com Menos de 3 Caracteres  
**Tipo:** Negativo  

**Passos:** 
1. Clicar em: **Adicionar Item**.   
2. Preencher **Nome**: `Ab`.  
3. Preencher **Descrição**.
4. Preencher **Preço**. 
5. Selecionar categoria.  
4. Clicar em **Salvar**.  

**Resultado esperado:** Falha na validação; modal permanece aberto.

---

### CT-M005 — Nome Vazio  
**Tipo:** Negativo  

**Passos:**  
1. Clicar em: **Adicionar Item**.  
2. Deixar nome vazio.  
3. Preencher **Descrição**.
4. Preencher **Preço**. 
4. Salvar.  

**Resultado esperado:** Erro indicando que o nome é obrigatório.

---

### CT-M006 — Descrição Vazia  
**Tipo:** Negativo  

**Passos:**  
1. Nome válido.  
2. Deixar descrição vazia.  
3. Preço e categoria válidos.  
4. Salvar.  

**Resultado esperado:** Erro informando que a descrição é obrigatória.

---

### CT-M007 — Descrição com Menos de 3 Caracteres  
**Tipo:** Negativo  

**Passos:**  
1. Nome válido.  
2. Descrição: `De`.  
3. Preço e categoria válidos.  
4. Salvar.  

**Resultado esperado:** Erro indicando que a descrição deve ter no mínimo 3 caracteres.

---

### CT-M008 — Preço Zero  
**Tipo:** Negativo  

**Passos:**  
1. Nome válido.  
2. Preço: `0`.  
3. Selecionar categoria.  
4. Salvar.  

**Resultado esperado:** `Preço deve ser maior que zero`.

---

### CT-M009 — Preço Negativo  
**Tipo:** Negativo  

**Passos:**  
1. Nome válido.  
2. Preço: `-10`.  
3. Selecionar categoria.  
4. Salvar.  

**Resultado esperado:** Mensagem de erro: `Preço deve ser maior que zero`.

---

### CT-M010 — Sem Categoria Selecionada  
**Tipo:** Negativo  

**Passos:**  
1. Nome válido.  
2. Descrição válida.  
3. Preço válido.  
4. Não selecionar categoria.  
5. Salvar.  

**Resultado esperado:** Sistema informa que a categoria é obrigatória.

---

## 5. CASOS DE TESTE — EDITAR ITENS (NEGATIVOS)

**Arquivo:** `edit-item-negative.spec.ts`

### CT-M011 — Editar com Nome Vazio  
**Tipo:** Negativo  

**Passos:**  
1. Abrir modal de edição.  
2. Apagar nome.  
3. Salvar.  

**Resultado esperado:** Erro: nome obrigatório.

---

### CT-M012 — Editar com Nome Menor que 3 Caracteres  
**Tipo:** Negativo  

**Passos:**  
1. Abrir edição.  
2. Nome: `Ab`.  
3. Salvar.  

**Resultado esperado:** Falha; modal permanece aberto; erro exibido.

---

### CT-M013 — Editar com Preço Negativo  
**Tipo:** Negativo  

**Passos:**  
1. Abrir edição.  
2. Preço: `-5`.  
3. Salvar.  

**Resultado esperado:** Mensagem: `Preço deve ser maior que zero`.

---

## 6. CASOS DE TESTE — ADICIONAR CATEGORIA (POSITIVOS)

**Arquivo:** `add-category.spec.ts`

### CT-M014 — Adicionar Categoria com Nome Válido  
**Tipo:** Positivo  

**Passos:**  
1. Abrir modal.  
2. Nome: `Bebidas`.  
3. Salvar.  

**Resultado esperado:** Categoria criada.

---

### CT-M015 — Adicionar Categoria com Nome Único  
**Tipo:** Positivo  

**Passos:**  
1. Nome: `Sobremesas`.  
2. Salvar.  

**Resultado esperado:** Categoria adicionada sem conflitos.

---

### CT-M016 — Adicionar Categoria com Nome Longo  
**Tipo:** Positivo  

**Passos:**  
1. Nome longo (máximo permitido).  
2. Salvar.  

**Resultado esperado:** Criada com sucesso.

---

## 7. CASOS DE TESTE — ADICIONAR CATEGORIA (NEGATIVOS)

**Arquivo:** `add-category-negative.spec.ts`

### CT-M017 — Nome da Categoria Vazio  
**Tipo:** Negativo  

**Passos:**  
1. Abrir modal.  
2. Deixar nome vazio.  
3. Salvar.  

**Resultado esperado:** Erro: nome obrigatório.

---

### CT-M018 — Nome da Categoria com Menos de 3 Caracteres  
**Tipo:** Negativo  

**Passos:**  
1. Nome: `Ab`.  
2. Salvar.  

**Resultado esperado:** Falha: nome deve ter 3+ caracteres.

---

### CT-M019 — Nome da Categoria Duplicado  
**Tipo:** Negativo  

**Passos:**  
1. Inserir nome já existente, ex.: `Bebidas`.  
2. Salvar.  

**Resultado esperado:** Erro de duplicação.

---

## 8. CASOS DE TESTE — EDITAR CATEGORIA (POSITIVOS)

**Arquivo:** `edit-category-positive.spec.ts`

### CT-M020 — Editar Categoria com Nome Válido  
**Tipo:** Positivo  

**Passos:**  
1. Abrir edição.  
2. Nome: `Bebidas e Sucos`.  
3. Salvar.  

**Resultado esperado:** Categoria atualizada.

---

### CT-M021 — Editar Categoria com Nome Único  
**Tipo:** Positivo  

**Passos:**  
1. Nome: `Doces`.  
2. Salvar.  

**Resultado esperado:** Atualização realizada.

---

### CT-M022 — Editar Categoria com Nome Longo  
**Tipo:** Positivo  

**Passos:**  
1. Nome longo dentro do limite.  
2. Salvar.  

**Resultado esperado:** Categoria atualizada com sucesso.

---

