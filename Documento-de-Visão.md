# 1. Escopo do Projeto
O projeto consiste no desenvolvimento de um Sistema de Gestão de Infrações Escolares (SGIE) para o IFPI. O sistema automatiza desde o relato inicial da indisciplina até o arquivamento da ocorrência, integrando professores, coordenadores, alunos e responsáveis em uma plataforma única com assinaturas digitais.

# 2. Diagrama de Classes

Atualmente, quando um aluno recebe uma advertência no IFPI, o SUAP não comunica automaticamente os pais ou responsáveis,ou seja,os própios professores,diretores,etc,precisam imprimir um aviso e entregar manualmente.

## 2.1 Instrução do problema
|     |     |
|---|---|
|O problema é | O processo de registro e controle de advertências dos alunos é feito de forma manual pelos professores, utilizando papéis ou planilhas. Muitas vezes, os professores esquecem de anotar as ocorrências, perdem registros ou não conseguem repassar essas informações corretamente para a coordenação e para os pais. Isso gera falhas na comunicação e dificulta o acompanhamento do comportamento dos alunos. |
|O que afeta | Esse problema afeta diretamente os professores, que precisam lidar com registros manuais e correm o risco de perder informações importantes; a coordenação pedagógica, que não tem um controle atualizado das advertências; os alunos, que podem não receber o acompanhamento disciplinar adequado; e os pais ou responsáveis, que muitas vezes não são comunicados sobre o comportamento dos filhos na escola. |
|O impacto do problema é | Perda de informações importantes sobre o comportamento dos alunos;Falta de comunicação entre professores, coordenação e responsáveis;Dificuldade de acompanhamento e análise de reincidência de advertências;Demora na tomada de decisões pedagógicas ou disciplinares;Falta de transparência, o que pode prejudicar a relação entre escola e família. |
|Uma solução seria | Um sistema centralizado que automatize notificações, sugira penalidades e gerencie assinaturas digitais.|

## 2.2 Problemas a serem resolvidos
1.Falta de comunicação imediata com os pais:
O SU
AP não envia nenhum aviso automático quando uma advertência é registrada, fazendo com que os responsáveis só saibam do problema muito tempo depois;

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

7.Custo e desperdício de papel:
O uso constante de impressões gera gastos e vai contra práticas sustentáveis de digitalização de processos;

8.Risco de falhas humanas:
Como tudo é manual, há chances de erros como esquecer de enviar o papel, entregar ao aluno errado ou não registrar o recebimento;

# 3. Descrição da Parte Interessada e do Usuário


## 3.1 Resumo das Partes Interessadas
-Direção Geral/Ensino: Interessados na conformidade legal e estatísticas;

-Corpo Docente: Interessados na agilidade do relato;

-Responsáveis: Interessados no acompanhamento imediato da conduta dos filhos.

## 3.2 Resumo dos Usuários
-Administrador: Gerencia usuários e permissões;

-Emissor (Prof./Coord.): Registra a ocorrência inicial;

-Gestor (Coordenador): Analisa, define penalidades e assina;

-Aluno/Responsável: Visualiza e assina a ciência da infração.

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto
O produto será uma melhoria do sistema SUAP já existente no IFPI.
Atualmente, quando uma advertência é registrada para um aluno, a comunicação com os pais não acontece automaticamente — os servidores precisam imprimir um aviso em papel e enviar manualmente.
O SGIE funcionará como um módulo complementar à gestão acadêmica, focado exclusivamente no ciclo de vida das sanções disciplinares conforme a Organização Didática do IFPI.

## 4.2 Resumo dos Recursos
-Notificações automáticas via e-mail/push;

-Motor de regras para sugestão de penalidades;

-Módulo de assinatura digital/token;

-Dashboard de reincidências.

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
1. RF01: Registro de infração com upload de evidências.

2. RF02: Envio automático de notificações aos responsáveis.

3. RF03: Consulta automática ao histórico de reincidências.

4. RF04: Geração de termos de ciência para assinatura digital.

5. RF05: Relatórios estatísticos de indisciplina.

6.Alertas para servidores:
Caso o responsável não visualize a advertência dentro de um tempo definido, o sistema alerta a escola.

# 6. Casos de Uso

## 6.1 Diagrama de Casos e Uso




## 6.2 Fluxo de Casos de Uso
1. Início: Professor relata a falta.

2. Notificação: Sistema avisa Coordenação e Pais.

3. Decisão: Coordenador aplica penalidade baseada no histórico.

4. Assinatura: Aluno e Pais assinam; Autoridades validam.

5. Fim: Status muda para "Concluída".  

# 7. Restrições

## 7.1 Restrições de Desing
-Interface responsiva (acesso via celular por pais e professores);

-Seguir o guia de identidade visual do IFPI.

## 7.2 Restrições de Segurança
-Conformidade com a LGPD (dados de menores);

-Assinaturas validadas por Token ou login único.

## 7.3 Restrições de Metodologia
-Desenvolvimento ágil (Scrum);

-Versionamento via Git.
