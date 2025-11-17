# 1. Escopo do Projeto
A digitalização no contexto educacional tem sido uma das principais tendências nos últimos anos, especialmente com a crescente adoção de tecnologias no ensino, tanto em escolas públicas quanto privadas. Este projeto visa automatizar e digitalizar processos da instituição de ensino, buscando otimizar a gestão acadêmica, o acompanhamento do progresso dos alunos e a interação entre professores,pais e alunos.

# 2. Problema

## 2.1 Instrução do problema
|     |     |
|---|---|
|O problema é | O processo de registro e controle de advertências dos alunos é feito de forma manual pelos professores, utilizando papéis ou planilhas. Muitas vezes, os professores esquecem de anotar as ocorrências, perdem registros ou não conseguem repassar essas informações corretamente para a coordenação e para os pais. Isso gera falhas na comunicação e dificulta o acompanhamento do comportamento dos alunos. |
|O que afeta | Esse problema afeta diretamente os professores, que precisam lidar com registros manuais e correm o risco de perder informações importantes; a coordenação pedagógica, que não tem um controle atualizado das advertências; os alunos, que podem não receber o acompanhamento disciplinar adequado; e os pais ou responsáveis, que muitas vezes não são comunicados sobre o comportamento dos filhos na escola. |
|O impacto do problema é | Perda de informações importantes sobre o comportamento dos alunos;Falta de comunicação entre professores, coordenação e responsáveis;Dificuldade de acompanhamento e análise de reincidência de advertências;Demora na tomada de decisões pedagógicas ou disciplinares;Falta de transparência, o que pode prejudicar a relação entre escola e família. |
|Uma solução seria | Implementar um Sistema Digital de Registro e Controle de Advertências, que permita aos professores registrar advertências de forma rápida e segura, diretamente em uma plataforma online.O sistema poderia:Armazenar todas as advertências no banco de dados da escola;Notificar automaticamente os pais sobre novas ocorrências;Gerar relatórios e históricos de advertências por aluno;Facilitar o acompanhamento pela coordenação pedagógica;Reduzir o retrabalho e os esquecimentos dos professores.Com essa solução, a escola teria um controle mais organizado e transparente, garantindo que todas as advertências sejam registradas corretamente e que os pais estejam sempre informados sobre o comportamento dos alunos.|

## 2.2 Problemas a serem resolvidos
-Embora o registro de advertências já seja feito de forma digital, o sistema atual não notifica os pais automaticamente. Isso obriga os professores e a coordenação a fazer o repasse manualmente, gerando atrasos e perda de informações.
-Como não há integração entre o sistema digital e os canais de comunicação (e-mail, aplicativo ou mensagem), é necessário imprimir ou preencher formulários físicos para entregar aos responsáveis, duplicando o trabalho.
-Devido à falta de notificação automática, muitos pais não ficam cientes das advertências dos filhos, o que dificulta o acompanhamento do comportamento e prejudica o vínculo entre escola e família.
-Mesmo que as advertências sejam registradas digitalmente, não há registro formal da data e do meio de comunicação utilizado para avisar os pais, tornando difícil comprovar que a escola notificou o responsável.
-O sistema existente não está conectado a serviços de e-mail, SMS ou aplicativos, limitando sua funcionalidade e reduzindo sua eficiência no acompanhamento disciplinar.

# 3. Descrição da Parte Interessada e do Usuário
-Professores: registram as advertências no sistema e acompanham o histórico dos alunos.
-Coordenação Pedagógica: monitora as ocorrências e gera relatórios de comportamento.
-Pais/Responsáveis: recebem notificações automáticas sobre as advertências dos filhos.
-Equipe Administrativa/TI: gerencia o sistema, mantém dados atualizados e garante o funcionamento.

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
1.Cadastro de responsáveis
Permitir que os responsáveis tenham acesso ao SUAP ou recebam notificações por e-mail/telefone.

2.Notificação automática
Assim que a advertência for registrada, o sistema envia uma notificação para o responsável.

3.Painel do responsável
Visualização das advertências, datas, motivos e professores que registraram.

4.Aviso com confirmação de leitura
O responsável deve confirmar que leu a advertência, e essa confirmação fica registrada no SUAP.

5.Histórico e relatórios
Listagem de todas as advertências de cada aluno, gerando relatórios para a coordenação.

6.Alertas para servidores
Caso o responsável não visualize a advertência dentro de um tempo definido, o sistema alerta a escola.

# 6. Restrições

## 6.1 Restrições de Design 
-A interface deve seguir o padrão visual atual do SUAP para manter consistência;

-As telas devem ser simples para que pais com pouca familiaridade com tecnologia consigam usar;

-O módulo precisa se adaptar tanto ao computador quanto ao celular (responsividade).

## 6.2 Restrições de Segurança
-As informações dos alunos são confidenciais e devem ser protegidas conforme a LGPD;

-O acesso dos responsáveis deve ser autenticado (login e senha, ou verificação por e-mail);

-Os servidores só podem visualizar os alunos pertencentes às suas turmas/setores;

Todas as ações devem ser registradas em log (quem registrou advertência, quando, quem visualizou etc.).
## 6.3 Restrições de Metodologia(Processos e Ferramentas)
-O sistema precisa ser compatível com a estrutura atual do SUAP (Django/Python, PostgreSQL);

-O desenvolvimento deve seguir metodologias ágeis simples (como Scrum ou Kanban), já que sou iniciante;

Ferramentas recomendadas:

.Git e GitHub para versionamento;

.Figma para prototipação;

.Postman para testar APIs;

.VS Code como editor de código;

-O módulo deve ser testado antes de ser integrado ao SUAP oficial para evitar erros no sistema principal.
