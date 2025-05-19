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

### 2. Processo de Coleta

A coleta é a ação em que um veículo retira mercadorias no cliente e leva ao centro de distribuição.

#### Descrição:

- Retirada de mercadorias e transporte ao centro de distribuição.

#### Responsáveis:

- **Setor de Coleta:** Agenda e registra a coleta
- **Motorista Designado:** Realiza a coleta e transporte

#### Etapas:

1. **Verificação de Disponibilidade:** Confirmação com cliente
2. **Registro da Coleta:** Data, horário, cliente, volume
3. **Triagem e Emissão do CTE:** Conhecimento de Transporte Eletrônico

#### Observações:

- Coleta ocorre apenas após confirmação de janela
- CTE é obrigatório para transporte

#### Associação com Coordenação:

| Tipo de Coordenação | Gera Ordem de Coleta |
|---------------------|----------------------|
| Tipo 1 – Coleta | ✅ |
| Tipo 2 – Reversa | ✅ |
| Tipo 4 – Transferência | ✅ |
| Tipo 8 – Recall | ✅ |
| Tipo 10 – Conferência sem Coleta | ✅ |
| Tipo 11 – Conferência com Coleta | ✅ |
| Tipo 12 – Operação de Insumo | ✅ |
| Tipo 14 – Dedicado | ✅ |
| Tipo 3 – Cliente Retira | ❌ |
| Tipo 13 – Pré-Coordenação | ❌ |

---

### 3. Processo de Coordenação – Transporte

É necessário abrir uma **Coordenação** sempre que for realizada uma operação de transporte.

#### Finalidade:

- Registro e controle de operações logísticas

#### Tipos de Coordenação:

- **Tipo 1 – Coleta:** Coletas frequentes — ✅ Ordem
- **Tipo 2 – Reversa:** Devoluções — ✅ Ordem
- **Tipo 3 – Cliente Retira:** Cliente retira carga — ❌ Ordem
- **Tipo 4 – Transferência:** Insumos entre unidades — ✅ Ordem
- **Tipo 5 – Autorização de Retorno:** Cargas recusadas
- **Tipo 6 – Devolução Interna:** Retorno ao armazém
- **Tipo 7 – Sobra:** Retorno de sobras — ❌ CTC
- **Tipo 8 – Recall:** Coleta em massa — ✅ Ordem
- **Tipo 10 – Conferência sem Coleta:** Conferência via app — ✅ Ordem
- **Tipo 11 – Conferência com Coleta:** Conferência + Coleta — ✅ Ordem
- **Tipo 12 – Operação de Insumo:** Mantas e loggers — ✅ Ordem
- **Tipo 13 – Pré-Coordenação:** Reporte de avarias — ❌ Ordem
- **Tipo 14 – Dedicado:** Transporte exclusivo — ✅ Ordem

#### Abertura e Gestão:

- As coordenações são abertas na tela do Luft.
