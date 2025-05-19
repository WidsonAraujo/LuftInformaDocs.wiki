# Documentação do Sistema de Logística e Transporte

Esta documentação descreve partes de um sistema utilizado para gerenciar operações de logística e transporte, focado em clientes, coleta e coordenação de serviços. Embora o nome específico do sistema não seja explicitamente mencionado em todas as fontes, uma das fontes faz referência à "tela do Luft" como o local onde as Coordenações são abertas, sugerindo uma associação com essa entidade.

O sistema abrange funcionalidades essenciais como o cadastro detalhado de clientes com contrato, a gestão do processo de coleta de mercadorias e a coordenação das diversas operações de transporte.

A estrutura do sistema inclui funcionalidades de cadastro e consulta de dados, gerenciamento de endereços, registro de serviços contratados, controle de processos operacionais como coleta e coordenação, e uma estrutura de banco de dados subjacente para armazenar essas informações.

## Módulos e Processos

---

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
- **Complemento:** Informações
