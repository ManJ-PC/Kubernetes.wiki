#Kubernetes
## First steps   -  Mindera Tech Day, 19 Oct.  César Rodrigues Senior Backend Developer @pontoporponto

* Devops. (infraestrutura e produção, projecto usa ano e meio)

* K8s .io (instrumentalizador de containers e escalona as máquinas disso com base na necessidade). orchestration

* 1 master e n nodes, e estado de kubernetes que o nosso container tenha.. nodes podem ser de diferentes providers etc

*kubernete object, tem a sua especificação, quais os estados do objecto que até nos temos.. exemplo .. pode ser mais ou menos direto.

ficheiro Json ou yammer..
1. 6anos o kunertes, 
2. surgiu na google
3. provisionar maq. visuais ou etc
4. equipa , digital ocean oferece kubernetes (nós e máquinas para esses nós), repairs e rotatividade e acontece ao lado.
5. pode ser mais fácil, vamos usar cluster de 10 nós, juntar as pessoas aos pairs. nem percebemos que máquinas são..
6. não gerir cluster de kubernets <- administrador de sistemas não é a área dele.
7. kube ctl


*  podemos ter vários containers dentro do mesmo pod (unidade mais básica de kubernetes)

* ctl

fizemos depls dpo pod
* dentro de um pod normalmente só está um container

### resources (stanging e produção, permite não tornar os pods gananciosos. memory leak.. don't should happens).
* CPU and memory, (muito simples)

* 2º objecto irá ser deployment e ciclo de via de um pod, métricas que um pod , deve ter!  ideia .. usar máquinas virtuais. Equivalente a ter uma image. 

Probes permite ver o estado dos containers. Define se o container está morto ou não e vê se está disponível para receber novos pedidos. 123

liveness
readiness
para fazer as probes,
Exec 
* TCP
* HTTP ** associa  a um sucesso **

de quanto a quanto tempo vou fazer and code networking, e dar na cara e dar pode a um pod que não esteja ready e der na cara..
se falhar na primeira já não vai escalonar!


* fazer isto no nosso employment e fazer isto e dizer que o nosso pod morreu.

* onde acham que a nossa .., config  se..: é a nível do container

### ReplicaSet
* ad hoc   , e o número de replicas e exagerar uum bocadinho, ter 3 nós

##Rollout Update Policy
num cluster de produção ou stanging, kubernetes permite desenvolver strategies para desenvolver este rollout

* determina os pods existentes e começas os pods, enquanto os novos não responderem recomeço aqui com os serviços,
qtos pods ha mais posso ter além das minhas réplicas
no mínimo, posso ter 3 podes sempre a correr! Api completamente diferente e 
retrocompatibilidade das API's e serviços antigos que funciona!

* imagem que define ao longo do tempo o roll out que o ficheiro pode ter, unavailable!
* no mínimo posso ter 3 pods sempre a responder!

** nunca posso passar dos 4..

## Service


* NodePort, dos nós
* node balnce , rededriona o trafego para o s dois serviços - Sugar para estes 2 serviços

--porta ao qual o serviço responde
-- senão apresento a minha carta de demissão

