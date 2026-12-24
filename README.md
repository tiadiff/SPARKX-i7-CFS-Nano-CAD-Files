# SPARKX i7 w/ or w/o CFS Nano - CAD Files

Due configurazioni per studiare la disposizione della stampante e progettare accessori. I modelli sono autonomi: non servono la base Atlante, l’impalcatura o altri file del progetto di partenza.

![La stessa stampante a sinistra senza accessori e a destra con il gruppo CFS Nano, i portabobine e i tubi](anteprima.png)

| Configurazione | FreeCAD | Mesh STL | Triangoli STL | Ingombro statico X × Y × Z in mm |
| :--- | :--- | :--- | ---: | :--- |
| SPARKX i7 | [Stampante](i7/SPARKX-i7.FCStd) | [STL](i7/SPARKX-i7.stl) | 556.653 | 469,6 × 431,3 × 456,3 |
| SPARKX i7 + CFS Nano | [Assieme](i7-cfs-nano/SPARKX-i7-CFS-Nano.FCStd) | [STL](i7-cfs-nano/SPARKX-i7-CFS-Nano.stl) | 751.957 | 547,9 × 537,9 × 648,5 |

**Il CFS Nano non è un CAD ufficiale Creality.** Il modulo, i supporti e i percorsi dei tubi e dei cavi sono ricostruiti da una guida di montaggio e da fotografie. Il progetto di origine indica un’incertezza di circa **±20 mm** per il gruppo. Le dimensioni in tabella descrivono le mesh in questa posa; non comprendono tutta la corsa del piatto e della testa né gli spazi di servizio. Verificare gli accoppiamenti sulla macchina reale.

## Quale file usare

- **FreeCAD**: la stampante è una mesh, non un solido parametrico. Nell’assieme, il gruppo CFS Nano contiene 14 oggetti separati in cinque sottogruppi: modulo e staffa, portabobine, quattro bobine, tubi PTFE e cablaggi. Si possono nascondere le sole bobine o l’intero gruppo.
- **STL binario**: importare in **millimetri**. Ogni STL rappresenta la configurazione completa, senza colori o struttura ad albero. Sono riferimenti di ingombro, non pezzi da stampare né volumi chiusi garantiti.
- **STEP Creality**: per la geometria CAD della sola macchina consultare [l’assieme originale](https://github.com/CrealityOfficial/SPARKX_I7/blob/1a4e5a87a7f6e6f950b192a888c6bcc0dd9d2760/mechanical/step/sparkx-i7-assembly.stp). Non è necessario scaricarlo per aprire questi modelli.

## Posizionamento e provenienza

L’origine XY è al centro dei quattro piedini. Il piano di appoggio è a quota zero, Z è rivolto verso l’alto e il frontale verso Y negativo. È stata rimossa la stessa traslazione verticale di 66,7 mm da stampante e kit, mantenendo l’orientamento del progetto. Per sovrapporre le varianti non ricentrarle separatamente.

- **Stampante**: oggetto `SagomaI7` della base Atlante B64, derivato dal [modello meccanico SPARKX i7 di Creality](https://github.com/CrealityOfficial/SPARKX_I7/tree/1a4e5a87a7f6e6f950b192a888c6bcc0dd9d2760/mechanical). Sono conservati tutti i 277.560 vertici e i 556.653 triangoli della mesh di riferimento, senza decimazione. La versione alleggerita dell’impalcatura non è stata usata.
- **Kit**: gruppo `CFSeBobine` dell’impalcatura B64.2, famiglia 77–79. Sono esclusi i moduli aggiuntivi della postazione, i volumi di rispetto e le dime.
- **Verifica**: i dati interni della mesh della stampante sono identici all’originale in entrambi i documenti FreeCAD. I primi 556.653 triangoli dei due STL coincidono, nello stesso ordine e nelle stesse coordinate. Il kit aggiunge 195.304 triangoli.

## Licenza e attribuzione

Modello meccanico SPARKX i7: Copyright © 2026 深圳市创想三维科技股份有限公司 (Creality). Questa raccolta è indipendente e non è una pubblicazione ufficiale Creality.

I modelli derivati sono distribuiti secondo la [Open Community License v1.1](LICENSE) (OCL v1.1), senza condizioni aggiuntive, come indicato nell’[avviso di licenza del produttore](https://github.com/CrealityOfficial/SPARKX_I7/blob/1a4e5a87a7f6e6f950b192a888c6bcc0dd9d2760/LICENSE). Il testo integrale disciplina la condivisione dei derivati e le limitazioni per l’uso commerciale.
