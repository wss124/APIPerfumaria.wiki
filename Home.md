# DOCUMENTO DE CASOS DE TESTE DE INTERFACE – IZZIORDER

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
5. Selecionar **Categoria**.  
6. Clicar em **Salvar**.  

**Resultado esperado:**  
- Item é criado e aparece na lista com nome `Pizza Teste` e preço `R$ 35,90`; mensagem `Item adicionado com sucesso`

---

### CT-M002 — Adicionar Item com Preço Inteiro  
**Tipo:** Positivo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:** 
1. Clicar em: **Adicionar Item**. 
2. Preencher **Nome**: `Água Mineral`.  
3. Preencher **Descrição**: `Água sem gás 500ml`.  
4. Preencher **Preço**: `4`.  
5. Selecionar categoria.  
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Item é criado e aparece na lista com preço `R$ 4,00`; mensagem `Item adicionado com sucesso`

---

### CT-M003 — Adicionar Item com Preço Mínimo (R$ 0,01)  
**Tipo:** Positivo
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.    

**Passos:**
1. Clicar em: **Adicionar Item**.  
2. Preencher **Nome**: `Item Promocional`.  
3. Preencher **Descrição**: `Item com preço simbólico`.  
4. Preencher **Preço**: `0.01`.  
5. Selecionar categoria.  
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Item é criado e aparece na lista com preço `R$ 0,01`; mensagem `Item adicionado com sucesso`

---

## 4. CASOS DE TESTE — ADICIONAR ITENS (NEGATIVOS)

**Arquivo:** `add-item-negative.spec.ts`

### CT-M004 — Nome com Menos de 3 Caracteres  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:** 
1. Clicar em: **Adicionar Item**.   
2. Preencher **Nome**: `Ab`.  
3. Preencher **Descrição**: `Descrição válida`
4. Preencher **Preço**.`25.00` 
5. Selecionar **Categoria**.  
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: o nome deve ter pelo menos 3 caracteres`

---

### CT-M005 — Nome Vazio  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:**  
1. Clicar em: **Adicionar Item**.  
2. Deixar **Nome** vazio.  
3. Preencher **Descrição**: `Descrição válida`
4. Preencher **Preço**: `25.00`
5. Seleciona **Categoria**. 
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: o nome deve ter pelo menos 3 caracteres`

---

### CT-M006 — Descrição Vazia  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:** 
1. Clicar em: **Adicionar Item**. 
2. Preencher **Nome**: `Item Válido`  
3. Deixar descrição vazia.  
4. Preencher **Preço**: `25.00`
5. Seleciona **Categoria**.  
6. Clicar em **Salvar**. 

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: a descrição deve ter pelo menos 3 caracteres`

---

### CT-M007 — Descrição com Menos de 3 Caracteres  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:**
1. Clicar em: **Adicionar Item**.  
2. Preencher **Nome**: `Item Válido`  
3. Preencher **Descrição**: `De`.  
4. Preencher **Preço**: `25.00`
5. Seleciona **Categoria**.   
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: a descrição deve ter pelo menos 3 caracteres`

---

### CT-M008 — Preço Zero  
**Tipo:** Negativo  
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.  

**Passos:**
1. Clicar em: **Adicionar Item**.  
2. Preencher **Nome**: `Item com Preço Zero`
3. Preencher **Descrição**: `Descrição válida` 
4. Preencher **Preço**: `0`.  
5. Selecionar **Categoria**.  
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: o preço deve ser maior que zero`

---

### CT-M009 — Preço Negativo  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:**
1. Clicar em: **Adicionar Item**.   
2. Preencher **Nome**: `Item com Preço Negativo`
3. Preencher **Descrição**: `Descrição válida`   
4. Preencher **Preço**: `-10`.  
5. Selecionar **Categoria**.  
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: o preço deve ser maior que zero`

---

### CT-M010 — Sem Categoria Selecionada  
**Tipo:** Negativo
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.    

**Passos:** 
1. Clicar em: **Adicionar Item**.  
2. Preencher **Nome**: `Item Sem Categoria`  
3. Preencher **Descrição**:`Descrição válida`  
4. Preencher **Preço**: `30.00`
5. Não selecionar **Categoria**.  
6. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: a categoria é obrigatória`

---

## 5. CASOS DE TESTE — EDITAR ITENS (NEGATIVOS)

**Arquivo:** `edit-item-negative.spec.ts`

### CT-M011 — Editar com Nome Vazio  
**Tipo:** Negativo  
**Pré-condições:** Usuário autenticado - página `/auth/menu` carregada - Já ter um Item criado. 

**Passos:**  
1. Clicar no botão de **Edição**.  
2. Apagar o nome do **Item**.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na edição do **Item**; modal permanece aberto; mensagem: `Erro: o nome deve ter pelo menos 3 caracteres`

---

### CT-M012 — Editar com Nome Menor que 3 Caracteres  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado - página `/auth/menu` carregada - Já ter um Item criado.  

**Passos:**  
1. Clicar no botão de **Edição**.  
2. Editar o campo **Nome**: `Ab`.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na edição do **Item**; modal permanece aberto; mensagem: `Erro: o nome deve ter pelo menos 3 caracteres`

---

### CT-M013 — Editar com Preço Negativo  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado - página `/auth/menu` carregada - Já ter um Item criado.  

**Passos:**  
1. Clicar no botão de **Edição**.  
2. Editar o **Preço**: `-5`.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
Falha na criação do **Item**; modal permanece aberto; mensagem: `Erro: o preço deve ser maior que zero`

---

## 6. CASOS DE TESTE — ADICIONAR CATEGORIA (POSITIVOS)

**Arquivo:** `add-category.spec.ts`

### CT-M014 — Adicionar Categoria com Nome Válido  
**Tipo:** Positivo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada. 

**Passos:**  
1. Clicar em: **Adicionar Categoria**.  
2. Preencher o **Nome**: `Bebidas`.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
Categoria criada; mensagem: `Categoria Adicionada`

---

### CT-M015 — Adicionar Categoria com números 
**Tipo:** Positivo
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.   

**Passos:** 
1. Clicar em: **Adicionar Categoria**. 
1. Preencher o **Nome**: `Lanches 2024`
2. Clicar em **Salvar**.

**Resultado esperado:** 
Categoria criada; mensagem: `Categoria Adicionada`

---

### CT-M016 — Adicionar Categoria com caracteres especiais
**Tipo:** Positivo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.  

**Passos:** 
1. Clicar em: **Adicionar Categoria**. 
2. Preencher o **Nome**: `Café & Chá`
3. Clicar em **Salvar**. 

**Resultado esperado:** 
Categoria criada; mensagem: `Categoria Adicionada`

---

## 7. CASOS DE TESTE — ADICIONAR CATEGORIA (NEGATIVOS)

**Arquivo:** `add-category-negative.spec.ts`

### CT-M017 — Nome da Categoria Vazio  
**Tipo:** Negativo  
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada. 

**Passos:**  
1. Clicar em: **Adicionar Categoria**.  
2. Deixar nome vazio.  
3. Clicar em **Salvar**. 

**Resultado esperado:** 
Categoria não é criada; mensagem : `Categoria precisa de nome`

---

### CT-M018 — Nome da Categoria Duplicado  
**Tipo:** Negativo 
**Pré-condições:** Usuário autenticado e página `/auth/menu` carregada.  

**Passos:**
1. Clicar em: **Adicionar Categoria**.  
2. Inserir **Nome**: `Categoria Duplicada` 
3. Clicar em **Salvar**.  

**Resultado esperado:** 
Categoria não é criada; mensagem : `Erro ao adicionar a categoria`

---

## 8. CASOS DE TESTE — EDITAR CATEGORIA (POSITIVOS)

**Arquivo:** `edit-category-positive.spec.ts`

### CT-M019 — Editar Categoria com Nome Válido  
**Tipo:** Positivo
**Pré-condições:** Usuário autenticado - página `/auth/menu` carregada - Ter uma Categoria já criada.  

**Passos:**  
1. Clicar no botão de **Edição** de alguma **Categoria**. 
2. Altera Nome do item, ex: `Bebidas e Sucos`.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
mensagem: `Categoria atualizada para ""`

---

### CT-M020 — Editar Categoria com Nome Único  
**Tipo:** Positivo 
**Pré-condições:** Usuário autenticado - página `/auth/menu` carregada - Ter uma Categoria já criada.   

**Passos:**  
1. Clicar no botão de **Edição** de alguma **Categoria**.
2. Altera o **Nome.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
mensagem: `Categoria atualizada para ""`

---

### CT-M021 — Editar Categoria com Nome Longo  
**Tipo:** Positivo 
**Pré-condições:** Usuário autenticado - página `/auth/menu` carregada - Ter uma Categoria já criada.   

**Passos:** 
1. Clicar no botão de **Edição** de alguma **Categoria**. 
2. Nome longo dentro do limite.  
3. Clicar em **Salvar**.  

**Resultado esperado:** 
mensagem: `Categoria atualizada para ""`

