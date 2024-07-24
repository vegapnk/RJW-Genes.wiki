## What ? 

Twinkification and Feminization slowly alter sexual partners. 

The changes are permanent, as they are done with genes. 

## How ? 

Both approaches follow the same general logic. 

- Pawn `A` has Twinkifier Gene and fucks Pawn `B`
- `B` receives a `twinkification progress` hediff with some effects
- Upon having ANY sex, `B` can gain genes from a relevant genepool. 
- Genes can be minor or major, depending on the progress of twinkification. 

Pawn `B` might be immune against twinkifier as normal immunity logic against diseases. 
But once the hediff is there, the twinkification can happen unless you wait for it to cool down.
Gene additions are subject to an application chance (25% for minor, 10% for major)
and might try to add a gene that already exists - then nothing happens. 

*Twink Genepool*: 

(as of version 2.2.0)

- (Minor) Body_Thin
- (Minor) Homosexual
- (Minor) Beard_NoBeardOnly
- (Minor) Small male genitalia
- (Major) Minor Vulnerability
- (Major) Infectious Homosexuality
- (Major) Delicate
- (Major) Beauty Pretty
- (Major) Fertile Anus

*Feminization Genepool*:
- (Minor) Long Hair
- (Minor) No-Beard
- (Minor) Small Male Genitals
- (Minor) No Cum
- (Minor) Big Breasts (will only show later)
- (Major) Female Only
- (Major) No Penis
- (Major) Minor Vulnerability

You can configure all genes, as well as their application chance, in the Genes` XML. 

*Why are these changes Genetic?* 
Because this is the genes mod, and I find things here quite robust.

## Good to Know 

- To stack up the Hediff, and to trigger the Changes, the sex must *finish*. So if anything interrupts your sex, nothing happens. 
- The process can also add genes that disable other genes (e.g. if you had an all-male gene, and then get an all-female gene). It follows base-logic which one is applied. 

## What can you configure? 

- The hediff-application chance and the severity per sex 
- The chance for minor and major changes 
- the list of major and minor genes 
- The hediffs currently also give small stat-changes, which can be altered as in any hediff. 

## For Modders 

**Adding** another gene in this style requires 1 Hediff (for the progress), 1 Mod-Extension to a Gene and 1 Patch that runs PostFix to Aftersexutility. 