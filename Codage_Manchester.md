# Codage Manchester

Le codage Manchester est un codage synchrone, ce qui signifie que, outre les données à transmettre, les signaux transmis intègrent également l'horloge de synchronisation nécessaire à leur décodage.

Valeurs à coder | Valeurs transmise
-- | --
0 logique | transition du niveau bas vers le niveau haut
1 logique | transition du niveau haut vers le niveau bas

Attention toutefois, cela peut être l'inverse. Les transitions du niveau haut au niveau bas indiquent alors des 0, ce qui suppose simplement que l'émetteur et le récepteur **s'accordent sur la même logique**.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/018e7df0-5385-4d42-b349-0df1396a00f0)
