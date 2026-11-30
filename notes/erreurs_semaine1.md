# Erreurs semaine 1, jour 1
1. Schema enforcement : une colonne en trop fait échouer l'écriture. Il faut mergeSchema ou ALTER TABLE ADD COLUMN.
2. Espace de noms Unity Catalog : catalog.schema.table, sans workspace.
3. Atomicité : tout ou rien. L'isolation concerne les transactions concurrentes.
4. Couche gold : c'est elle qui alimente les tableaux de bord, pas le silver.

`S1J1: questions lakehouse/Delta/medaillon, 11/15`