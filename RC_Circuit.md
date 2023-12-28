# Circuit RC

## Filtre passe bas du 1er ordre.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/25b816de-8736-4445-8e9a-4dc7c8e76352)

### Cas aux limites et identification du filtre.
 
Rappel : l'impédance du condensateur vaut $$\boxed{Z_C = \frac{1}{jC\omega}}$$

Pour identifier rapidement de quoi il s'agit prenons le cas aux limites : 
Si $\omega \rightarrow 0$ alors $Zc \rightarrow \infty$ (Refaire le schéma en supprimant la branche contenant le condensateur) et $U_S = U_E$

Si $\omega \rightarrow \infty$ alors $Zc \rightarrow 0$ (Refaire le schéma en remplaçant la branche du condensteur par un fil) et $U_S \rightarrow 0$

Avec le cas aux limites on observe déjà que les hautes fréquences sont atténués **d'où l'appellation du filtre passe-bas**. 

### Fonction de transfert.

La fonction de transfert est définie par : 

$$\boxed{\underline{H}(j\omega) = \frac{\underline{U_s}}{\underline{U_e}}}$$

$$\frac{\underline{U_s}}{\underline{U_e}} = \frac{\frac{1}{jC\omega}}{R + \frac{1}{jC\omega}} = \frac{1}{1+jRC\omega}$$

En posant $$\omega_0 = \frac{1}{RC}$$

On obtient $$\boxed{\underline{H}(j\omega) = \frac{1}{1+j\frac{\omega}{\omega_0}}}$$

### Diagramme de Bode - Pulsation de coupure à -3dB

#### Représentation de la courbe de gain

Le module de la fonction de transfert est appelé gain.


$$|\underline{H}(j\omega)| = \frac{1}{\sqrt{1+(\frac{\omega}{\omega_0})²}}$$

Par définition On définie le gain en décibel ainsi : 

$$\boxed{G_{dB} = 20log|\underline{H}(j\omega)|}$$

$$= -10log(1+(\frac{\omega}{\omega_0})²)$$

On représente le gain en décibel non pas en fonction de $\dfrac{\omega}{\omega_0}$ (ou $\omega$ ou $f$) mais en fonction de $\log\dfrac{\omega}{\omega_0}$ (la plage de fréquence pouvant s'étendre de quelques $Hz$ à $10^6\,Hz$ et plus)

Si $\omega$ petit devant $\omega_0$ alors $G_{dB}\simeq 0$

Si $\omega$ grand devant $\omega_0$ alors $G_{dB}\simeq -20\log\dfrac{\omega}{\omega_0}$ droite de pente $-20\,dB$ par décade ce qui signifie que si 
$\omega$ est multiplié par 10, $\log\dfrac{\omega}{\omega_0}$ augmente de 1 et $G_{dB}$ diminue de $20dB$

## Charge d'un condensateur

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/8f1bdc30-5868-41eb-a4b3-a6d1ca1bdc86)

## Décharge d'un condensateur

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/56a33959-cb95-4717-971e-14dc7ccb6b8c)
