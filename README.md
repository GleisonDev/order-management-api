# 🛒 Sistema de Gestão de Pedidos e Produtos

Este projeto é um sistema de Back-end completo que gerencia **Produtos**, **Clientes** e **Pedidos**, desenvolvido com **Spring Boot 3** e **Java 17+**. Ele demonstra a aplicação da **Arquitetura Hexagonal (Ports and Adapters)** para garantir a separação da lógica de negócio (Domínio) das preocupações de infraestrutura.

---

## 🌟 Destaques e Boas Práticas

* **Arquitetura Hexagonal (Ports and Adapters):** O código é estritamente separado. A **Camada de Aplicação/Domínio** (Services) define as interfaces (Ports) que são implementadas pelos **Adaptadores de Infraestrutura** (Controllers e Gateways/Repositories).
* **Controle de Estoque Transacional:** O módulo de Pedidos garante que o estoque do produto seja **decrementado** na criação e **revertido** automaticamente no cancelamento (utilizando `@Transactional`).
* **Tratamento de Erros Profissional:** Um **`GlobalExceptionHandler`** (`@ControllerAdvice`) é responsável por mapear exceções de domínio (`ResourceNotFoundException`, `BusinessValidationException`) para respostas HTTP coerentes (`404` e `400`).
* **Padrão REST Coerente:** Todos os recursos utilizam o **Soft Delete** (`DELETE /recurso/{id}`) e retornam o status `204 No Content` para operações de inativação.

---

## ⚙️ Tecnologias e Dependências

| Categoria | Tecnologia/Padrão |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3 |
| **Arquitetura** | **Arquitetura Hexagonal** (Ports/Adapters) |
| **Persistência**| Spring Data JPA, Hibernate |
| **Banco de Dados**| H2 (Em Memória para Dev) |
| **Documentação**| SpringDoc (Swagger/OpenAPI 3) |
| **Ferramentas** | Maven, Lombok |

---

## 📦 Estrutura Completa da API (Endpoints)

| Módulo | Método | Endpoint | Descrição | Status HTTP |
| :--- | :--- | :--- | :--- | :--- |
| **Produto** | `POST` | `/produtos` | Cria um novo produto. | `201 Created` |
| **Produto** | `GET` | `/produtos/{id}` | Busca produto ativo por ID. | `200 OK` / `404` |
| **Produto** | `PATCH`| `/produtos/{id}` | Atualiza dados parciais do produto. | `200 OK` / `404` |
| **Produto** | `DELETE`| `/produtos/{id}` | Inativa o produto (Soft Delete). | `204 No Content` |
| **Cliente** | `POST` | `/clientes` | Cadastra novo cliente (valida unicidade de CPF/E-mail). | `201 Created` / `400` |
| **Cliente** | `GET` | `/clientes/{id}` | Busca cliente ativo por ID. | `200 OK` / `404` |
| **Cliente** | `PATCH`| `/clientes/{id}` | Atualiza dados do cliente. | `200 OK` / `400` |
| **Cliente** | `DELETE`| `/clientes/{id}` | Desativa o cliente (Soft Delete). | `204 No Content` |
| **Pedido** | `POST` | `/pedidos` | Cria pedido (diminui estoque e valida cliente). | `201 Created` / `400` |
| **Pedido** | `GET` | `/pedidos/{id}` | Busca pedido por ID. | `200 OK` / `404` |
| **Pedido** | `PATCH`| `/pedidos/{id}/status`| Atualiza o status (pode devolver estoque no CANCELADO).| `200 OK` / `400` |
| **Pedido** | `DELETE`| `/pedidos/{id}` | Inativa o pedido (Soft Delete). | `204 No Content` |

---

## 🏃 Como Clonar e Rodar o Projeto

### Pré-requisitos
* **JDK 17** ou superior instalado. O projeto inclui o **Maven Wrapper**, então não é necessário instalar o Maven separadamente.

### Passos de Execução

**Clone o repositório:**

```bash
git clone https://github.com/GleisonDev/order-management-api.git
cd order-management-api
```

**Execute o Spring Boot usando o Maven Wrapper:**

**Windows (PowerShell)**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux ou macOS**

```bash
./mvnw spring-boot:run
```

Com a aplicação rodando em `http://localhost:8080`, abra o [Swagger UI](http://localhost:8080/swagger-ui.html) para testar os endpoints.

---

## 🔎 Validação manual: pedidos e estoque

Com a aplicação rodando, use o [Swagger UI](http://localhost:8080/swagger-ui.html) para testar a API e o [Console H2](http://localhost:8080/h2-console) para conferir os dados gravados.

### Acessar o H2 pelo navegador

Abra o [Console H2 no navegador](http://localhost:8080/h2-console), preencha os campos abaixo e clique em **Connect**.

| Campo | Valor |
| :--- | :--- |
| **Driver Class** | `org.h2.Driver` |
| **JDBC URL** | `jdbc:h2:mem:lanchonetebd` |
| **User Name** | `sa` |
| **Password** | Deixe em branco |

Para listar as tabelas, execute:

```sql
SHOW TABLES;
```

No painel lateral, clique no nome de uma tabela para preencher a consulta e depois clique em **Run** para visualizar os registros.

### Validar a baixa e a devolução de estoque

Use os exemplos JSON da seção abaixo e substitua os IDs de exemplo pelos IDs retornados pela API.

| Etapa | Ação no Swagger | Resultado esperado |
| :--- | :--- | :--- |
| 1. Preparar os dados | Cadastre um produto com **10 unidades** em `POST /produtos` e um cliente de teste em `POST /clientes`. | O produto aparece no H2 com estoque **10**. |
| 2. Criar um pedido | Envie `POST /pedidos` com **2 unidades** do produto. | O pedido é criado (`201 Created`) e o estoque cai de **10 para 8** no H2. |
| 3. Cancelar o pedido | Envie `PATCH /pedidos/{id}/status` com `{"novoStatus":"CANCELADO"}`, usando o ID retornado na etapa anterior. | O pedido fica com status `CANCELADO` e o estoque volta de **8 para 10**. |
| 4. Testar estoque insuficiente | Tente criar um novo pedido de **11 unidades**. | A API retorna `400 Bad Request` e o estoque permanece em **10**. |

> Use o H2 apenas para consultar os dados. Faça as alterações pelo Swagger para que as regras da API sejam executadas. O H2 é local e em memória: os registros de teste são perdidos ao reiniciar a aplicação.

---

## 📄 Exemplos de Payload (JSON)

Para facilitar os testes via Postman ou Swagger, seguem exemplos de *payloads* de sucesso e de erro para os endpoints cruciais.

### 1. Cadastro de Produto (`POST /produtos`)

Cadastre o produto antes de criar o pedido e anote o ID retornado.

```json
{
  "nome": "Smartphone Top de Linha",
  "descricao": "Telefone com câmera de 200MP e 12GB RAM.",
  "preco": 4500.50,
  "estoqueAtual": 10
}
```
### 2. Cadastro de Cliente (`POST /clientes`)

Cadastre um cliente de teste e anote o ID retornado.

```json
{
  "nome": "Bruce Wayne",
  "email": "bruce.wayne@empresa.com",
  "cpf": "12345678901"
}
```

### 3. Cadastro de Pedido (Sucesso) (`POST /pedidos`)

Substitua `clienteId` e `produtoId` pelos IDs retornados nos cadastros.

```json
{
  "clienteId": 1,
  "itens": [
    {
      "produtoId": 1,
      "quantidade": 2
    }
  ]
}
```

### 4. Atualização de Status para CANCELADO (`PATCH /pedidos/{id}/status`)

Use o ID retornado na criação do pedido. O cancelamento devolve as unidades ao estoque.

```json
{
  "novoStatus": "CANCELADO"
}
```

### 5. Exemplo de Erro (Business Validation-Estoque)

Com 10 unidades em estoque, solicitar 11 deve retornar `400 Bad Request`. Use os IDs do cliente e do produto que você cadastrou.

```json
{
  "clienteId": 1,
  "itens": [
    {
      "produtoId": 1,
      "quantidade": 11
    }
  ]
}
```
