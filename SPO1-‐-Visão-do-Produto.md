### Introdução ao problema

Com a nossa app e website "DriveEase" pretendemos oferecer aos nossos clientes uma ampla gama de veículos ao melhor preço do mercado e sempre com a melhor qualidade, tanto a nível "físico", ou seja, oferecer sempre o nosso produto limpo, apresentável e mecanicamente confiável, tanto a nível profissional, ou seja o atendimento ao cliente. Pretendemos também facilitar a forma como é feito a aluguer dos automóveis, por oferecer, várias formas de pagamento, diferentes locais de levantamento/entrega das viaturas, bem como exigir a caução mais baixa do mercado.
Posto isto em prática pretendemos, divulgar e associar a nossa empresa nos mais reconhecidos sites de reserva de automóveis e hotéis e assim ficar nacionalmente e mundialmente reconhecidos de forma a obter o máximo de clientes satisfeitos possível.

### Requisitos Funcionais

**RF01** - Um utilizador deve poder fazer login no sistema usando o seu nome de utilizador e a sua palavra passe, após ter efetuado registo com o respetivo nome de utilizador e palvra passe.

**RF02** - O sistema deve verificar a disponibilidade do veículo na data e local inseridos pelo cliente.

**RF03** - O sistema deve fazer um resumo de todas as informações relativas á reserva antes de ser efetuado o pagamento.

**RF04** - O sistema deve verificar se o pagamneto efetuado pelo cliente foi dado como confirmado.

**RF05** - O sistema deve enviar um email de confirmação da reserva do veículo e um email a confirmar o levantamento/entrega do automóvel. 

### Requisitos não funcionais

**RNF01** - A componente referente á comunicação, por intermédio de mensagens, deve ser suportada pela aplicação de forma independente;

**RNF02** - O utilizador ao se registar deve usar um e-mail e um nº de telemóvel válidos;

**RNF03** - A app, deve ser compatível com o Android 9.0 ou superior e com o iOS 11 ou superior, assim como deve ter compatibilidade com a versão atual ou superior do browser escolhido caso seja utilizado na web.

### Stakeholders

**Clientes** - Os clientes usam o nosso website ou app para através de um registo/login procurar a viatura nos dias e local pretendidos que mais se adequa às suas necessidades.

**Oficinas** - As oficinas que têm um contrato com as nossas lojas em diferentes locais, são usadas para conseguir manter a nossa frota automóvel mecanicamente fiável o mais depressa possível.

### Processos de negócio

**Gestão de aluguer (levantamento/entrega) das viaturas** - O cliente entra no site ou na app da empresa de aluguer, após o registo e login. O cliente introduz as datas de aluguer e os locais de levantamento e entrega, navega pelos veículos disponíveis e seleciona quaisquer extras desejados. O sistema processa a solicitação e verifica a disponibilidade do veículo, após confirmar os detalhes da reserva, e confirmar o pagamento, uma vez que a reserva e o pagamento é confirmada, o sistema envia automaticamente uma confirmação para o cliente por email. O cliente pode de acordo com a politica da empresa editar detalhes da sua reserva (hora e data de levantamento do veículo, até 24 horas antes) e cancelar a reserva (até 24 horas gratuitamente, com taxa se cancelar até menos de 24 horas). No dia agendado, o cliente dirige-se ao local de levantamento designado e depois de confirmar os dados com a rececionista, é efetuado o pagamento da caução, depois um representante da empresa verifica rapidamente os documentos, verifica o estado do automóvel e entrega as chaves do veículo ao cliente. Durante o período de aluguer, o cliente tem acesso a informações úteis através do site ou da aplicação móvel, como localização do veículo, instruções de utilização, e suporte ao cliente. No final do período de aluguer, o cliente devolve o veículo no local e data acordados/reservados, depois um representante da empresa realiza uma nova inspeção do veículo, registando qualquer dano adicional e cobrando a caução deixado no inicio caso tiverem sido registados danos. Após a conclusão da inspeção, o cliente finaliza o processo de devolução, com os rececionistas da agência de destino, confirmando a entrega das chaves.

**Gestão de manutenção das viaturas** - Cabe a um representante da empresa de cada agência, agendar as manutenções programdas de cada veículo de modo que não interfiram com os alugueres. Caso ocorram manutenções não programadas, cabe a este representante, tomar a decisão de acordo com a situação, caso ocorra algum problema com a viatura enquanto esta está em periodo de aluguer, o cliente deve informar a empresa e dirigir se ate á agência com a viatura caso seja possível, depois o representante da empresa deve avaliar o que aconteceu e caso tenha sido algo não intencional deverá atribuir outra viatura ao cliente e levar o carro até á oficina respetiva. Caso não seja possível dirigir se com o carro até á agência, o representante da empresa deve acionar seguro/reboque e garantir o retorno do cliente e ocupantes até á agência, onde lhe atribuirá uma nova viatura até ao fim do periodo de aluguer. Caso tenha acontecido algum acidente, deve ser acionado o seguro do automóvel e será cobrada a caução deixada no inicio pelos danos ao cliente. Para quaiquer destas situações, a oficina contratada com cada agência, deve gerar um orçamento e um prazo para o serviço e deverá garantir esse prazo para poder ter o carro operacional de volta na agência.

**Gestão de avaliação e feedback daos clientes** - Após a devolução do veículo, o cliente é convidado por email a realizar um inquerito de avaliação sobre a experiência de aluguer através do site ou da aplicação móvel. Após o envio do feedback, a empresa envia um email de agradecimento ao cliente por partilhar as suas opiniões e contribuir para a melhoria contínua dos serviços. Depois uma equipe responsável analisa os feedbacks recebidos, identificando tendências, pontos fortes e áreas de melhoria. Após a análise dos feedbacks, a empresa implementa ações corretivas para resolver quaisquer problemas identificados, sempre visando aprimorar a qualidade do serviço. A empresa continua a monitorar e agregar feedbacks regularmente, e a ajustar os seus processos conforme necessário para garantir que as expectativas dos clientes sejam atendidas e superadas de forma contínua.