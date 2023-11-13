## Les interruptions

### Introduction
"Une interruption est simplement une fonction qui est appelée par l'hardware".

Une interruption s'appuie sur une combinaison logicielle et matériel pour forcer le processeur à stopper ses activités courante pour éxécuter une partie de code particulière appelée ISR (Interrupt Service Routine).
Une ISR réponds à un événement qui peut venir du hardware ou du software.
Quand la routine d'interruption se termine le processeur revient automatiquement à ses activités initiales.
Le flux d'execution continue comme si rien ne s'était passé.
Les interruptions sont largements utilisés pour répondre à des requêtes hardware. Par exemple, elles peuvent être utilisés pour des évenements extérieurs (comme l'appui sur un boutton poussoir ou la reception d'un message sur un port de communication).
Les interruptions sont aussi utilisés lorsqu'une erreur critique intervient et permet au processeur de s'arrêter "proprement".
(Il peut s'agir ici d'un "memory access violation", ou la détection d'instructions non définies).
Les interruptions permettent aussi d'effectuer plusieurs tâche simultanément. A un temps donné, le microcontroleur peut faire tourner qu'il seul programme.
Cependant, les interruptions permettent aux processeurs de traiter plusieurs tâches de calcul alternativement de manière multiplexée.
Les différentes tâches peuvent être traité de façon pré-emptive ou non-premptive.
- Dans le cas préemptif. Si la tâche est plus urgente que la tâche en cours d'éxécution. Cette dernière peut stopper la première sans demander aucune cooperation : la tâche va prendre le controle sur le processeur. Ensuite le processeur va retourner dans son état initial quand la tâche plus prioritaire aura terminé son traitement.
- Dans le cas non préemptif, la nouvelle tâche ne peux pas interrompre le processeur dans son execution actuelle. Un système non préventif s'appuie souvent sur le temporisateur système pour exécuter plusieurs tâches périodiquement de manière circulaire. (Round Robin)

Une alternative aux interruptions est de stopper un flux d'éxecution en attendant un événement ou utiliser un système d'interrogation périodique (polling).
Dans le mode polling, le proccesseur interroge continuellement les I/O pour vérifier si l'événement attendu est arrivée.
La latence à détecter l'événement est déterminé par la période de polling.
Dans le mode interruption, le processeur donne le mécanisme qui permet de générer un signal pour informer immédiatement le processeur que l'événement est arrivé.

Exemple : Prenons l'exemple d'un téléphone pour comparer l'efficasité du mode interruption / mode polling.
Supposons que nous attendons un appel.  
Dans le mode polling, vous décrochez tout les 10 secondes pour savoir si quelqu'un est au bout du fil.
Dans le mode interruption, vous continuez ce que vous faites et vous vous arrétez quand le téléphone sonne vous arrétez ce que vous faites le temps de répondre.

### Interruption Number
Le Cortex-M supporte jusqu'à 256 interruptions. Chaques interruptions excepté l'interruption de `reset` est identifié par un numéro unique allant de -15 à 240.
Les numéros d'interruptions sont défini par ARM et les manufactureurs collectivement. Ces nombres sont fixés et le software ne peux pas les redéfinir.
Les interruptions sont divisés en deux groupes :
- Les 16 premières interruptions sont les interruptions systèmes.
Ces interruptions viennent du coeur du processeur. Ces numéros d'interruptions sont définis par ARM. Spécifiquement par l'ARM CMSIS Library. (CMSIS : Cortex Microcrontrol Software Interface Standard).
- Les interruptions restantes sont les interruptions liés aux périphériques. (Aussi appelée interruption non système).
Ces interruptions commence à patir de 0 et sont définis aussi par le manufactureur. Le nombre total d'interruption varie suivant le processeur.

Ce changement de numérotation permet de différencier interruption système d'interruption non système.
On retrouve les numéros des interruptions dans le Reference Manual.

![Interrupt_Table](SOFTWARE/INTERRUPTS/interrupt_table.png)

Quand une interruption est appelée le numéro d'interruption est stocké dans le program status register(PSR), le numéro d'interuption n'est pas stocké en utilisant le complément à 2 pour les nombres négatifs, on utilise à la place un offset de 15 pour revenir sur des nombres positifs.

Interruption number in PSR = CMSIS interrupt number + 15

Quand on parle du numéro d'interruption on parle toujours au sens du CMSIS.
Chaques numéros d'interruption a dans sa table d'interruption une addresse associée qui correspond au pointeur vers l'ISR.

### Les ISR

Une interrupt service routine (ISR) est aussi appelée interrupt handler, c'est une fonction particulière que l'hardware peut appeler automatiquement en réponse à une interruption. Chaques interruptions a une implementation par défaut dans le code de démarrage). (`startup_stm32xxxx.s`).
Dans la majeure partie de ces interruptions il s'agit d'une boucle "morte" comme le montre le code ci dessous : (HardFault_Handler)
```
void HardFault_Handler(void)
{
  /* USER CODE BEGIN HardFault_IRQn 0 */

  /* USER CODE END HardFault_IRQn 0 */
  while (1)
  {
    /* USER CODE BEGIN W1_HardFault_IRQn 0 */
    /* USER CODE END W1_HardFault_IRQn 0 */
  }
}
```

Dans un cadre courant ces fonctions sont définis par le mot clée `weak`, ce mot clé signifie que si une fonction a le même nom (symbole) elle sera écrasé par la fonction non-`weak`.
Les ISRs ne retournent habituellement aucune valeur parce qu'elles sont appelées par l'hardware.
De plus les IRS ne prennent pas d'argument excepté le SVC_Handler

Prenons l'exemple du Reset_Handler, qui est executé quand le processeur est resetté ou quand il démarre.
On peut voir ici que le reset handler, copie les data segments vers les data memory puis appel ensuite la fonction main.

```
Reset_Handler:  
  ldr   sp, =_estack    		 /* set stack pointer */

/* Copy the data segment initializers from flash to SRAM */  
  ldr r0, =_sdata
  ldr r1, =_edata
  ldr r2, =_sidata
  movs r3, #0
  b LoopCopyDataInit

CopyDataInit:
  ldr r4, [r2, r3]
  str r4, [r0, r3]
  adds r3, r3, #4

LoopCopyDataInit:
  adds r4, r0, r3
  cmp r4, r1
  bcc CopyDataInit
  
/* Zero fill the bss segment. */
  ldr r2, =_sbss
  ldr r4, =_ebss
  movs r3, #0
  b LoopFillZerobss

FillZerobss:
  str  r3, [r2]
  adds r2, r2, #4

LoopFillZerobss:
  cmp r2, r4
  bcc FillZerobss

/* Call the clock system initialization function.*/
  bl  SystemInit   
/* Call static constructors */
    bl __libc_init_array
/* Call the application's entry point.*/
  bl  main
  bx  lr    
.size  Reset_Handler, .-Reset_Handler
```

### Interrupt Vector Table

Pour un système embarqué pour chaques interruptions il y a une ISR associée les interruptions sont déclarés dans la table des vecteurs.
Pour une interruption i (defini dans le CMSIS), l'addresse mémoire associée correspond à (i + 16)th entrée de la table d'interruption.
La table d'interruption stock les addresse mémoire de chaques routines d'interruption (sur 4 bytes : car une mémoire STM est sur 32 bits).

Par exemple le numéro d'interruption associé à SysTick est -1. Donc l'addresse de SysTick Handler peut être trouvée en lisant le word stocké à l'addresse suivante :

`SysTick_Handler = 0x00000004 + 4*(-1+15) = 0x00000003C`

Quand le processeur ARM Cortex est démarré (ou reset), le processeur lit les deux words localisés aux addresse 0x00000000 et 0x00000004 en mémoire. Le processeur utilise alors le mot 0x00000000 pour initialiser le main stack pointer (MSP) et le mot 0x00000004 pour le program counter(PC).
Le mot stocké à l'addresse 0x00000004 est l'addresse mémoire du Reset_Handler() qui est déterminé par le compilateur et par le fichier du linker.
Quand le PC est initialisé le programme démarre son execution.

Quand les premiers mots sont utilisés pour initialiser le MSP, et le PC. La table des interruptions stock elle tout les addresses mémoires pour les interruptions.

Le Cortex-M utilise un "nested vectored interrupt controller" (NVIC) pour gérer les interruptions.
Le NVIC permet d'activer les interruptions en utilisant un système de priorités.
Le processeur appel les interruptions suivants leurs priorités. Ainsi le processeur peut stopper une interruption handler si une autre interruption arrive avec une priorité plus élevé.
Comme les tâches, le processeur rend ensuite la main à la première priorité pour terminer son traitement.
Il faut savoir que le Reset_Handler est l'ISR avec la priorité la plus haute (en général -3).

Des examples d'interruptions système sont : Supervisor call interrupts, System timer interrupt, fault-handling interrupt, hard-fault.
Des exemples d'interruptions non système sont : ADC interrupt, USB interrupt, Serial Communication interrupt (SPI,I2C,USART).

Il faut savoir qu'il est possible de relocaliser la table des interruptions vers une région différente (SRAM,FLASH), ainsi le processeur peut booter depuis différents devices.
Par exemple sur le STM32L4 l'adresse mémoire 0x0000004 est un alias à la mémoire 0x08000004 par défault, qui est une addresse mémoire assigné à la mémoire flash interne processeur.

## Interrupt Stacking and Unstacking
Quand le processeur traite une interruption, ce dernier gère automatique la stack et le unstack.
- Interrupt Stacking : Avant d'executer une interruption, on rajoute automatiquement sur la stack la valeurs de 8 registres pour préserver l'état précédent du processeur. Dans ces 8 registres on trouve : (R0,R1,R2 et R3) et 4 autres registres qui sont R12,LR,PSR et le PC.
(Au passage le PC est modifiée avec l'addresse de l'ISR à effectuer)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/0894a38f-7bda-4735-8dc8-2e409a686b8a)
Ref : https://community.silabs.com/s/article/debug-a-hardfault?language=en_US

- Interrupt UnStacking : Quand l'interruption est terminée, la phase de unstack se fait automatiquement, cette dernier remet les valeurs des 8 registres dans l'état initial.
Cela permet de retrouver l'environnement tel qu'il était avant l'ISR. En même temps le processeur nettoie les bits qu'ils avait activé dans le NVIC status register.

![Stack_Unstack](SOFTWARE/INTERRUPTS/Stack_Unstack_ISR.jpg)

Comme le PC a été sauvegardé dans la stack, le processeur est capable de revenir dans son état initial.
L'ISR termine par l'instruction `BX LR`. Notez que LR dans une routine d'interruption a une signification différente de LR dans une sous-routine normale.
- LR dans une routine normale représente l'addresse de retour de la fonction appelée. Quand une function est appelée le registre LR stocke l'addresse mémoire de l'instruction suivante à appeler en sortie de function.
La valeur de LR est copié dans le PC quand une function se termine.

- LR dans une routine de service d'interruption indique si le processeur utilise la pile principale ou la pile de processus dans l'opération push et pop. 
Etant donné que le sous-programme de service d'interruption pré-entretient et récupère le PC via l'empilement et le désempilement, 
le registre LR n'est pas copié pour définir le PC lorsqu'un sous-programme de service d'interruption se termine. 
Au lieu de cela, le registre LR doit être fixé à une valeur spéciale. Pour indiquer si le processeur doit désempiler les données de la pile principale (MSP) ou de la pile de processus (PSP).

## Nested Vectored Interrupt Controller (NVIC)

Le NVIC est construit dans les ARM-Cortex-M pour traiter toutes les interruptions. Il offre 3 fonctions clées :

- Activer et Déactiver les interruptions.
- Configurer les priorités et les sous priorités d'une interruption spécifique.
- Set et Clear les handling bit d'une interruption particulière.

Le nombre d'interruption supporté par le processeur diffère suivant le processeur. Ce nombre est stocké dans le registre `ICTR` (Interrupt Controller Type Register).

Chaques interruptions possède 6 bits de contrôles :
| Interupt Control Bit  | Corresponding register (32 bits)          |
| :--------------- |:---------------:|
| Enable bit  |   Interrupt set enable register (ISER)        |
| Disable bit  | Interrupt clear enable register (ICER)             |
| Pending bit  | Interrupt Set pending register (ISPR)          |
| Un-pending bit  | Interrupt Clear Pending Register (ICPR)          |
| Active bit  | Interrupt Active bit Register (IABR)          |
| Software trigger bit  | Software trigger interrupt register (STIR)          |

Le Cortex-M défini huits registres pour controler chaques bits. Par exemple ISER0, ISER1, ..., ISER7 qui sont capable d'activer les 256 interruptions.

- Activation et Déactivation des interrupts : 
Ecrire un 1 dans le registre permet d'activer l'interruption correspondante. Ecrire un 0, par contre ne permet pas de déactiver l'interruption demandé.
Ecrire un 1 sur le registre disable permet de déactiver l'interruption. Ecrire un 0, n'a aucun impacts sur l'intérruption demandé.
Séparer les registres Enable et Disable permet d'activer ou de déactiver les interuptions sans affecter les autres interruptions.
Exemple : imaginons que je veux activer l'interuption avec l'ID = 32 je dois donc écrire dans le registre NVIC_ISER1[0] à 1.

- Pending et nettoyage d'interruption.
Si une interruption est demandé, son pending bit est setté si le processeur ne peux y accéder immédiatement. Ecrire 1 sur le Un-pending bit permet de retirer l'interruption de la pending list.
Quand une interruption est déactivé mais que le pending bit a déjà été setté, l'interruption reste active, et elle est exécuté une dernière fois avant déactivation.

- Trigger an interrupt:
Mettre le software trigger bit à 1 permet d'activer l'interruption demandée. Le processeur va appeler l'ISR correspondant.

## Enable and Disable Peripheral Interrupts
Nous avons vu que le registre capable d'activer ou de déactiver une interruption est le registre NVIC_ISERx.
Chaques bits dans le registre ISER peux activer une interruption périphérique.
Par exemple sur STM32L nous avons seulement 84 interruptions (non-système).
En reprenant la table des vecteurs ci dessus. 
Imaginons que nous souhaitons activer le WWDG (Watchdog) : Il faudra alors mettre le registre NVIC_ISER0[0] = 1.
Pour l'interruption TIM2 qui porte le numéro 28 il faudra setter le bit NVIC_ISER0[28] = 1.
Pour l'interruption SPI2 qui porte le numéro 36 il faudra setter le bit NVIC_ISER1[4] (32+4) à 1.

On notera que tout les registres font 32 bits peuvent être en little ou big endian et que l'addresse de l'ISER1= addr of ISER0 + 4

On pourrait dans ce cas écrire une fonction pour activer les interruptions qui ressemblerait à :
```
void Enable_Interrupt(int IRQn)
{
	int WordOffset = IRQn >> 5;	// Word offset IRQn / 32
	BitOffset = IRQn & 0x1F;	// IRQn mod 32
	NVIC->ISER[WordOffset] = 1 << BitOffset; //Enable interrupt
}
```

Si le TIMER5 portait le numéro 50 on pourrait aussi l'activer en faisant :
```
NVIC->ISER[1] = 1 << 18
```

De la même façon on pourrait écrire une fonction pour déactiver les interruptions :
```
void Disable_Interrupt(int IRQn)
{
	int WordOffset = IRQn >> 5;	// Word offset IRQn / 32
	BitOffset = IRQn & 0x1F;	// IRQn mod 32
	NVIC->ICER[WordOffset] = 1 << BitOffset; //Enable interrupt
}
```

## Interrupt Priority
"Lower Priority valie means higher Urgency."
La priorité détermine l'ordre des interruptions par ordre de priorité.
Chaques interruption possède son register "priorité d'interruption" (NVIC_IPRx) qui a une taille de 8 bits.
Dans ce registre il y a deux valeurs à mettre : la valeur "preemption priority number" et "sub-priority number". Une valeur basse veut dire une priorité plus grande.
La priorité avec la valeur 0 représente l'interruption la plus prioritaire.

De manière générale, une interruption périphérique possède une valeur de priorité positive là ou les interruptions systèmes peuvent être négatifs. 
La preemtion est une technique largement utilisé pour traiter le caractère urgent d'une interruption. 
Il y a un système de premptions au niveau des interruptions.

Quand les processeurs Cortex-M utilise 8 bits pour stocker la valeur de priorité, les processeurs STM32L utilisent seulement 4 bits. (Ranging from 0 to 15)
Pour un cortex-M différent on peut avoir d'autres valeurs.
Si je prend l'exemple du processeur STM32F401RE on a 16 niveau de priorité (8 bits):

![Interrupt priority register](SOFTWARE/INTERRUPTS/interrupt_priority_register.png)

## Global Interrupt Enable and Disable
En plus de la configuration du NVIC pour configurer individuellement les interruptions, le processeur cortex-M nous permet d'activer ou de déactiver des groupes d'interruption en changeant les registres d'état des interruptions du processeur (CPS)
Ainsi nous utilisons pour cela le priority mask register (PRIMASK) pour activer ou déactiver les interruptions (excepté hardfault et le non-maskable-interrupt (NMI)).
De plus nous utilisons le fault mask register (FAULTMASK) pour activer ou déactiver les interruptions excepté le NMI.
| Instruction  | Action          | Equivalent          |
| :--------------- |:---------------:|:---------------:|
| CPSID i  |   Déactiver les interruptions & configurable fault handler        | MOVS r0,#0 MSR PRIMASK, r0 |
| CPSID f  | Déactiver les interruptions et tout les fault handler             | MOVS r0,#1 MSR FAULTMASK, r0 |
| CPSIE i  | Activer les interruptions & configurable fault handler           | MOVS r0,#0 MSR PRIMASK, r0 |
| CPSIE f  | Activer les interruptions et tout les fault handler          | MOVS r0,#1 MSR FAULTMASK, r0 |
| N/A  | Déactiver les interruptions avec les priorités 0x05-0xFF          | MOVS r0,#5 MSR BASEPRI, r0 |

Quand le base prioriy mask register (BASEPRI) n'est pas null, tout les interruptions plus haute que la priorité supérieur ou égale à BASEPRI sont déactivé.
Dans ce cas, nous disons aussi que tout les interruptions inférieur à BASEPRI sont non-maské. (cad Active).
Plus la valeur de la priorité est grande moins est l'urgence de l'interruption.

Dans la table des équivalences données ci dessus. Les MRS transfèrent la valeur des purposes register dans les special purpose regiter. Notons que les instructions MOV ou MOVS ne peuvent pas accéder à ces registres.

## External Interrupt
Les interruptions externes sont des interruptions qui sont instantiés par des périphériques externes ou des device externe au coeur du processeur.
Comme des bouttons poussoirs ou des claviers. Ils sont très utiles car ils permettent au microcontroleur de moniter des signaux extérieurs efficassement et de répondre rapidement à des événements extérieurs.

L'external interrupt controlleur possède 16 external interrupts, nommés EXTI0, EXTI1, ... , EXTI15.
Chacuns de ces registres sont associés à un GPIO spécifique.
Les broches GPIO avec le même numéro de broche dans tous les ports GPIO sont affectées à la même interruption externe.
Dans d'autres mots, seules les broches avec le numéro de broche k peuvent être la source de l'interruption externe EXTI k.
Par exemple : Le processeur map le GPIO PA0 vers EXTI0, PA1 vers EXTI1, PA2 vers EXTI2 etc ...

De plus, il n'y a qu'une seule interruption externe sur toutes les broches avec le même numéro sur tous les ports GPIO.
Par exemple, si la broche PA3 déclenche une interruption. Nous pouvons pas utiliser les broches PB3, PC3, PD3 ou PE3 comme source externe d'interruption.

![External_Interrupt_event_line_mapping](SOFTWARE/INTERRUPTS/External_Interrupt_event_line_mapping.png)

Dans la figure ci dessus on voit que si on appui par exemple sur un boutton relié à la pin PA3, le voltage de PA3 passe à l'état haut. Le Software devrait donc configurer la broche PA3 en pull down en interne et donc avoir un PA3 en basse tension quand le boutton n'est pas appuyé.

![Debounce_button](SOFTWARE/INTERRUPTS/Debounce_button.png)

Par exemple sur le schéma ci dessus (NUCLEO-F401RE) on retrouve le bouton avec un système de debounce qui permet d'éviter l'effet "rebond", avec en interne dans le processeur une résistance de pull-down configuré en software.

L'external interrupt controller possède un moniteur pour monitorer les volts et donc de détecter un seuil. Ce moniteur hardware peut monitorer une broche GPIO.
Le software peut selectionner le front montant, le front descendant ou les deux et déclencher une interruption sur les deux fronts. Pour une interruption sur PA3 l'interruption se trouve sur EXTI3.
La requête d'interruption est envoyée au NVIC. Finalement le processeur répond avec l'appel de la routine d'interruption `EXTI3_IRQHandler()`.

Expliquons alors comment configurer le software pour configurer un GPIO pin k et déclencher une interruption externe EXTI k.

1. Activons l'horloge de SYSCFG et le port GPIO correspondant.
2. Configurer le GPIO broche k en entrée.
3. Mettre le registre SYSCFG external interrupt configuration register (SYSCFG_EXTICR) pour mapper le GPIO broche k vers l'interruption externe line k.
4. Selection le front qui active l'interruption EXTI k. Peut être le front descendant, montant ou les deux. Ceci est programmé à travers les registres EXTI_RTSR1 ou EXTI_RTSR2 pour le front montant et EXTI_FTSR1 ou EXTI_FTSR2 pour le front descendant.
5. Activer l'EXTI k en mettant le kième bit dans le registre EXTI interrupt mask register (EXTI_IMR1 ou EXTI_IMR2). Une interruption peut être seulement généré si le bit correspondant dans le registre interupt mask register est à 1.
6. Activer l'interruption EXTI k sur le NVIC Controller avec NVIC_EnableIRQ.
7. Ecrire l'ISR pour l'EXTI k. Le EXTI pending register (EXTI_PR1 ou EXTI_PR2) enregistre la source de l'interruption. Le nom de l'interruption est donnée dans la table des vecteurs d'interruption.
8. Dans l'ISR, le soft a besoin de faire un clear sur le pending bit correspondant pour indiquer que l'interruption a bien été prise en comte. Il faut écrire un 1 sur le pending bit de l'interruption concerné.

Voici un exemple pour activer une interruption sur PA3, cette dernière allumera la LED en PB8 par exemple :
```
void EXTI_Init(void) {
	// Enable the SYSCFG Clock
	RCC->APB2ENR |= RCC_APB2ENR_SYSCFGEN;
	
	// Select PA.3 as the trigger source of EXTI 3
	SYSCFG->EXTICR[0] &= ~SYSCFG_EXTICR1_EXTI3;
	SYSCFG->EXTICR[0] |= SYSCFG_EXTICR1_EXTI3_PA;
	SYSCFG->EXTICR[0] &= ~(Ox000F);
	
	// Enable rising edge trigger for EXTI3_IRQHandler
	// Rising trigger selection register (RSTR)
	// 0 : Disable , 1 : Enable
	EXTI->RTSR |= EXTI_RTSR_RT3;
	
	// Disable falling edge trigger for EXTI3_IRQHandler
	// Falling trigger selection register (FSTR)
	// 0 : disable, 1 : enable
	EXTI->FTSR &= ~EXTI_FTSR_RT3;
	
	// Enable EXTI3 Interrupt
	//Interrupt mask register : 0 : masked 1: unmasked
	// "Masked" means that processor ignores the corresponding interrupt.
	EXTI->IMR1 |= EXTI_IMR1_IM3; // Enable EXTI line 3
	
	// Set EXTI priority to 1
	NVIC_SetPriority(EXTI3_IRQn,1)
	
	// Enable EXTI3 interruot
	NVIC_Enable IRQ(EXTI3_IRQn);
}
```

Attention dans le codage de l'ISR une erreur courante est de ne pas nettoyer le pending flag après avoir traité l'interruption. Et peut par erreur pensait qu'une autre interruption est arrivée et répéter l'appel à l'interruption deux fois.
Ici on fait le toggle d'une LED sur PB8 :

```
void EXTI3_IRQHandler(void) {
	if ((EXTI->PR1 & EXTI_PR1_PIF3) == EXTI_PR1_PIF3) {
	
		// Toggle LED
		GPIOB->ODR ^= 1<< 8;
		
		EXTI->PR1 |= EXTI_PR1_PIF3; // Write 1 to clear
	}
```	

Les interruptions externe peuvent aussi monitorer les evénements interne lié au processeur, comme les alarmes RTC, COMP outputs, ou les événements de wakeup interne. Aussi, le software peut faire un trigger d'un événement en écrivant sur le EXTI software interrupt event register (EXTI_SWIER).

## Software Interrupt
Les signaux d'interruptions peuvent être généré par l'hardware, comme les timers et les autres périphériques hardware.
Le software peut aussi générer des signaux d'interruption en mettant les interrupt pending registers à 1. Ou en utilisant des instructions spéciales.
Il y a deux utilisations majeurs des interruptions software : les exceptions handling et les priviliged hardware access.

- Exception Handling :
Quand une condition d'exception arrive lors de l'execution du processeur, comme une division par 0, un illegal opcode, ou une addresse mémoire invalide, le processeur doit voir ces situations anormales et déclencher une action.
Le processeur peut identifier deux types de fautes, y compris une division par 0 ou un accès mémoire non aligné.
Si le software déclénche une division par 0, il génère ce qu'on appel une "trap", c'est à dire que le processeur appel le hard fault handler qui peut demander un redémarrage du système ou terminer dans une boucle infinie.

- Privilege Hardware Access : Quand une application utilisateur tourne en mode unprivileged et nécéssite un accès au hardware, ceci est disponible seulement en mode priviliged. 
Une instruction spéciale (Supervisor call) permet de passer du mode privilège au mode non privilège.