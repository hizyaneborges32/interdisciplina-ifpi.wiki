# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo;

<img width="805" height="440" alt="Image" src="https://github.com/user-attachments/assets/23c23bc0-5295-4487-915d-b8f4e12ca651" />

# 3. Catálogo de Classes

| Classe | Descrição | Atributos Principais |
| :--- | :--- | :--- |
| **Pessoa** | Superclasse abstrata que representa qualquer indivíduo que interage com o sistema. | Nome, email, telefone, cpf |
| | | |
| **Aluno** | Subclasse de Pessoa. Representa o estudante que cometeu a infração e alvo das medidas disciplinares. | matricula, turma, id_responsavel |
| | | |
| **Usuario** | Subclasse de Pessoa. Representa os servidores (Professores, Coordenadores, Direção) que operam o sistema. | siape, cargo, assinatura_digital |
| | | |
| **Infracao** | Classe central que armazena os detalhes da ocorrência relatada e gerencia seu ciclo de vida. | data_hora, local, descricao, status |
| | | |
| **Penalidade** | Representa a sanção aplicada à infração, baseada na Organização Didática do IFPI. | tipo_penalidade, fundamentacao_legal |
| | | |
| **Assinatura** | Registra a ciência digital dos envolvidos para fins de validade jurídica e conclusão do processo. | token_val, data_hora_assin |

# 4. Dicionário de Dados

| Classe | Atributo | Tipo | Descrição | Regras/Restrições |
| :--- | :--- | :--- | :--- | :--- |
| **Pessoa** | nome | String(100) | Nome completo da pessoa. | Obrigatório |
| | email | String(100) | Email para login e notificações. | Obrigatório, Único |
| | telefone | String(15) | Telefone de contato com DDD. | Obrigatório |
| | cpf | String(11) | Cadastro de Pessoa Física. | Único, Apenas números |
| | | | | |
| **Aluno** | matricula | String(50) | Matrícula única do aluno no IFPI. | Chave Primária |
| | turma | String(20) | Identificação da turma e curso. | Obrigatório |
| | id_responsavel | Integer | FK que liga o aluno ao seu responsável. | Obrigatório |
| | | | | |
| **Usuario** | siape | String(20) | Matrícula do servidor federal. | Chave Primária |
| | cargo | Enum | Função (Professor, Coordenador, Direção). | Obrigatório |
| | assinatura_digital | String(255) | Hash da assinatura para validade jurídica. | Único |
| | | | | |
| **Infracao** | id_infracao | Integer | Identificador único da ocorrência. | Chave Primária |
| | data_hora | Timestamp | Data e hora em que a infração ocorreu. | Obrigatório |
| | local | String(100) | Local onde ocorreu o fato. | Obrigatório |
| | descricao | Text | Relato detalhado do incidente ocorrido. | Obrigatório |
| | tipo_indisciplina | Enum | Classificação (Leve, Média ou Grave). | Conforme Org. Didática |
| | status | Enum | Estado atual (Aberta, Análise, Concluída). | Valor padrão: "Aberta" |
| | | | | |
| **Penalidade** | id_penalidade | Integer | Identificador da sanção aplicada. | Chave Primária |
| | tipo_penalidade | Enum | Medida aplicada (Suspensão, Advertência). | Obrigatório |
| | fundamentacao | Text | Artigo da Organização Didática que justifica. | Obrigatório |
| | prazo_ciencia | Date | Data limite para o aluno/pais assinarem. | Obrigatório |
| | | | | |
| **Assinatura** | id_assinatura | Integer | Identificador do registro de assinatura. | Chave Primária |
| | token_val | String(256) | Código de autenticidade da assinatura. | Único, Gerado pelo sistema |
| | data_hora_assin | Timestamp | Registro de quando a ciência foi dada. | Automático |
| | ip_origem | String(45) | Endereço IP de quem assinou (auditoria). | Automático |