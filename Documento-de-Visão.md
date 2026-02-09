# 1. Escopo do Projeto
O objetivo deste projeto é desenvolver um módulo digital dentro do SUAP do IFPI que permita a comunicação automática de advertências para os pais ou responsáveis pelos alunos. O sistema atual não envia essas informações diretamente, exigindo o uso de avisos impressos e entregues manualmente. Com a nova solução, todo o processo será digital, rápido e sem necessidade de papel.

# 2. Diagrama de Classes

Atualmente, quando um aluno recebe uma advertência no IFPI, o SUAP não comunica automaticamente os pais ou responsáveis,ou seja,os própios professores,diretores,etc,precisam imprimir um aviso e entregar manualmente.

## 2.1 Instrução do problema
|     |     |
|---|---|
|O problema é | O processo de registro e controle de advertências dos alunos é feito de forma manual pelos professores, utilizando papéis ou planilhas. Muitas vezes, os professores esquecem de anotar as ocorrências, perdem registros ou não conseguem repassar essas informações corretamente para a coordenação e para os pais. Isso gera falhas na comunicação e dificulta o acompanhamento do comportamento dos alunos. |
|O que afeta | Esse problema afeta diretamente os professores, que precisam lidar com registros manuais e correm o risco de perder informações importantes; a coordenação pedagógica, que não tem um controle atualizado das advertências; os alunos, que podem não receber o acompanhamento disciplinar adequado; e os pais ou responsáveis, que muitas vezes não são comunicados sobre o comportamento dos filhos na escola. |
|O impacto do problema é | Perda de informações importantes sobre o comportamento dos alunos;Falta de comunicação entre professores, coordenação e responsáveis;Dificuldade de acompanhamento e análise de reincidência de advertências;Demora na tomada de decisões pedagógicas ou disciplinares;Falta de transparência, o que pode prejudicar a relação entre escola e família. |
|Uma solução seria | A solução é desenvolver um módulo digital integrado ao SUAP que permita que todas as advertências registradas para um aluno sejam comunicadas automaticamente aos pais ou responsáveis, sem necessidade de enviar avisos em papel.|

## 2.2 Problemas a serem resolvidos
1.Falta de comunicação imediata com os pais:
O SUAP não envia nenhum aviso automático quando uma advertência é registrada, fazendo com que os responsáveis só saibam do problema muito tempo depois;

2.Dependência de avisos em papel:
A escola precisa imprimir advertências e enviá-las manualmente para os pais, o que aumenta o risco de perda, atraso ou esquecimento;

3.Processo lento e burocrático:
O uso de papel torna o processo demorado e exige trabalho extra dos servidores, que precisam imprimir, assinar, entregar e registrar tudo manualmente;

4.Falta de confirmação de leitura:
Não existe uma forma de verificar se os pais realmente receberam e leram a advertência;

5.Ausência de um histórico centralizado para responsáveis:
Os pais não têm acesso digital organizado às advertências do aluno, dificultando o acompanhamento do comportamento escolar;

6.Baixa eficiência no acompanhamento disciplinar:
A coordenação não consegue identificar rapidamente se os responsáveis estão cientes e envolvidos no processo educativo do aluno;

6.Custo e desperdício de papel:
O uso constante de impressões gera gastos e vai contra práticas sustentáveis de digitalização de processos;

7.Risco de falhas humanas:
Como tudo é manual, há chances de erros como esquecer de enviar o papel, entregar ao aluno errado ou não registrar o recebimento;

# 3. Descrição da Parte Interessada e do Usuário


1. Coordenação Pedagógica:

-Responsável por acompanhar a disciplina dos alunos;

-Precisa de um sistema eficiente que facilite o registro, controle e acompanhamento das advertências;

-Interesse: melhorar a comunicação com os responsáveis e reduzir retrabalho manual.


2. Professores e Servidores:

-São quem registra advertências no SUAP;

-Necessitam de um processo simples, rápido e confiável;

-Interesse: eliminar uso de papel e garantir que os responsáveis estejam cientes das advertências.


3. Pais e Responsáveis pelos Alunos:

-São os principais destinatários das advertências;

-Precisam receber notificações de forma rápida, clara e acessível;

-Interesse: acompanhar o comportamento dos alunos e estar informados sem depender de papel.


4. Alunos:

-São os sujeitos das advertências;

-Interesse: garantir que o acompanhamento disciplinar seja transparente e que informações cheguem aos responsáveis corretamente.


5. Equipe que desenvolverá o projeto do IFPI:

-Responsável por implementar, manter e integrar o novo módulo ao SUAP;

-Interesse: garantir compatibilidade, segurança e estabilidade do sistema.

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto
O produto será uma melhoria do sistema SUAP já existente no IFPI.
Atualmente, quando uma advertência é registrada para um aluno, a comunicação com os pais não acontece automaticamente — os servidores precisam imprimir um aviso em papel e enviar manualmente.
A proposta é criar um módulo digital dentro do próprio SUAP que envie notificações diretamente para os responsáveis (por e-mail, aplicativo ou painel do responsável), eliminando o uso de papel e agilizando o processo.

## 4.2 Resumo dos Recursos
-Envio automático de advertências para pais e responsáveis;

-Área no SUAP onde os responsáveis podem visualizar todas as advertências do aluno;

-Registro de confirmação de leitura pelo responsável;

-Histórico de advertências organizado por data;

-Painel administrativo para que servidores possam registrar advertências sem precisar imprimir avisos.

# 5. Recursos do Produto(Funcionalidade)
1.Cadastro de responsáveis:
Permitir que os responsáveis tenham acesso ao SUAP ou recebam notificações por e-mail/telefone.

2.Notificação automática:
Assim que a advertência for registrada, o sistema envia uma notificação para o responsável.

3.Painel do responsável:
Visualização das advertências, datas, motivos e professores que registraram.

4.Aviso com confirmação de leitura:
O responsável deve confirmar que leu a advertência, e essa confirmação fica registrada no SUAP.

5.Histórico e relatórios:
Listagem de todas as advertências de cada aluno, gerando relatórios para a coordenação.

6.Alertas para servidores:
Caso o responsável não visualize a advertência dentro de um tempo definido, o sistema alerta a escola.

# 6. Restrições

## 6.1 Restrições de Design 
-A interface deve seguir o padrão visual atual do SUAP para manter consistência;

-As telas devem ser simples para que pais com pouca familiaridade com tecnologia consigam usar;

-O módulo precisa se adaptar tanto ao computador quanto ao celular (responsividade).

## 6.2 Restrições de Segurança
-As informações dos alunos são confidenciais e devem ser protegidas conforme a LGPD(Lei Geral de Proteção de Dados Pessoais — lei brasileira (Lei nº 13.709/2018) que define como dados pessoais devem ser coletados, usados, armazenados e protegidos.);

-O acesso dos responsáveis deve ser autenticado (login e senha, ou verificação por e-mail);

-Os servidores só podem visualizar os alunos pertencentes às suas turmas/setores;

Todas as ações devem ser registradas em log (quem registrou advertência, quando, quem visualizou etc.).
## 6.3 Restrições de Metodologia(Processos e Ferramentas)
-O sistema precisa ser compatível com a estrutura atual do SUAP (Django/Python, PostgreSQL);

-O desenvolvimento deve seguir metodologias ágeis simples (como Scrum ou Kanban).

Ferramentas recomendadas:

1.Git e GitHub para versionamento;

2.Figma para prototipação(Figma é uma ferramenta de design que permite criar protótipos e layouts de telas de sites e sistemas.);

3.Postman para testar APIs(Postman é uma ferramenta usada para testar APIs, que são os “canais” de comunicação entre o sistema e outras partes (como o SUAP ou envio de notificações).);

4.VS Code como editor de código.

-O módulo deve ser testado antes de ser integrado ao SUAP oficial para evitar erros no sistema principal.
