### 1. Cadastro de Cliente (com contrato)

Este módulo, documentado sob o nome "Cadastro de Cliente - Clientes (com contrato) {01.04}", é utilizado para o cadastro e consulta das informações gerais do cliente. A tela é organizada em abas:

#### Aba: Dados

- **Finalidade:** Cadastro e consulta de informações gerais, etapa principal do registro inicial.  
  Permite localizar, incluir, alterar, excluir e visualizar dados essenciais.

##### Campos e Funções:

- **Empresa:** Código ou nome da empresa vinculada ao cliente (dropdown) — **Obrigatório**
- **Cliente:** Código identificador do cliente — **Obrigatório**
- **CNPJ:** Formato `00.000.000/0000-00` — **Obrigatório**
- **Razão Social:** Nome empresarial registrado — **Obrigatório**
- **Fantasia:** Nome comercial — **Obrigatório**
- **Telefone:** Formato (XX) XXXX-XXXX ou (XX) XXXXX-XXXX — **Obrigatório**
- **Fax:** Canal secundário de contato — **Opcional**
- **E-mail Financeiro:** E-mail para assuntos financeiros — **Obrigatório**
- **E-mail Envio Faturamento:** E-mail para envio de notas fiscais — **Opcional**
- **E-mail Envio XML:** E-mail para arquivos XML das notas — **Obrigatório**
- **Gerente Conta:** Responsável comercial — **Opcional**
- **Coordenador(a):** Coordenador da conta — **Opcional**
- **Atendente CRM:** Ligado ao time de relacionamento — **Opcional**
- **Resp. Anál. Recl. Qualid.:** Responsável por SAC/reclamações — **Opcional**
- **Cliente Grupo:** Categoria do cliente (ex: Indústria, Farma) — **Obrigatório**

---

#### Aba: Endereço

- **Finalidade:** Registro do endereço fiscal e/ou operacional do cliente.

##### Campos:

- **CEP:** Obrigatório (pode usar auto-preenchimento)
- **Endereço:** Nome da via — **Obrigatório**
- **Número:** Número do imóvel — **Obrigatório** (aceita "S/N")
- **Complemento:** Informações adicionais — **Opcional**
- **Bairro:** Bairro — **Obrigatório**
- **Município:** Cidade — **Obrigatório**
- **Estado:** UF (ex: SP, RJ) — **Obrigatório**
- **País:** Ex: Brasil — **Obrigatório**

##### Funcionalidades recomendadas:

- Auto-preenchimento por CEP (ViaCEP)
- Validações (UFs limitadas, número aceitando "S/N")
- Dropdowns inteligentes baseados em CEP
- Futuro uso de geolocalização

##### Campos obrigatórios para gravação:

- CEP, Endereço, Número, Bairro, Município, Estado, País

---

#### Aba: Serviço(s) Contratado(s)

- **Finalidade:** Registro dos serviços contratados pelo cliente.

##### Grid Superior:

- Tipo de Operação
- Tipo de Armazenagem
- Empresa / Filial
- Nome
- Início e Fim da Operação

##### Subaba Dados:

- Seq.
- Tipo de Operação (Transporte ou Armazenagem)
- Tipo de Armazenagem (Armazém Geral, Depósito, Filial)
- Empresa / Filial — **Obrigatório**
- Datas de Operação

##### Outras Subabas:

- Parâmetros Transporte
- Observações

##### Controles:

- Botões de adicionar, remover, navegar entre registros

---

## Seções
- [Voltar](Home)