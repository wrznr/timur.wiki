This page contains information on the `DMOR` (the original report is not available anymore, cf. [Fitschen 2004](http://www.ims.uni-stuttgart.de/forschung/ressourcen/lexika/IMSLex/fitschendiss.pdf) for more information) inflection classes implemented in `timur` so far.

##### Table of Contents  
[Noun inflection](#ninfl)  
[Verb inflection](#vinfl)  
[Adjective inflection](#ainfl)

<a name="ninfl"/>

## Noun inflection

### Feminine

#### NFem-Deriv

Used for derived nouns like *Biegung* and *Unwegbarkeit*.

| Case       | Singular  | Plural |
|------------|-----------|--------|
| **Nom**    | *Biegung* | *Biegungen* |
| **Gen**    | *Biegung* | *Biegungen* |
| **Dat**    | *Biegung* | *Biegungen* |
| **Acc**    | *Biegung* | *Biegungen* |

#### NFem_0_n

Nouns with *n* plural and no changes in singular, e.g. *Kammer*.

| Case       | Singular  | Plural |
|------------|-----------|--------|
| **Nom**    | *Kammer* | *Kammern* |
| **Gen**    | *Kammer* | *Kammern* |
| **Dat**    | *Kammer* | *Kammern* |
| **Acc**    | *Kammer* | *Kammern* |

### Masculine

#### NMasc_es_e

Nouns with *e* plural and (e)s genitive, e.g. *Tag*.

| Case       | Singular  | Plural |
|------------|-----------|--------|
| **Nom**    | *Tag* | *Tage* |
| **Gen**    | *Tags*, *Tages* | *Tage* |
| **Dat**    | *Tag*, *Tage* | *Tagen* |
| **Acc**    | *Tag* | *Tage* |

#### NMasc_es_en

Nouns with *en* plural and (e)s genitive, e.g. *Schmerz*.

| Case       | Singular  | Plural |
|------------|-----------|--------|
| **Nom**    | *Schmerz* | *Schmerzen* |
| **Gen**    | *Schmerzes* | *Schmerzen* |
| **Dat**    | *Schmerz*, *Schmerz* | *Schmerzen* |
| **Acc**    | *Schmerz* | *Schmerzen* |

#### NMasc_es_e$

Nouns with *e* umlaut plural and (e)s genitive, e.g. *Arzt*.

| Case       | Singular  | Plural |
|------------|-----------|--------|
| **Nom**    | *Arzt* | *Ärzte* |
| **Gen**    | *Arzts*, *Arztes* | *Ärzte* |
| **Dat**    | *Arzt*, *Arzte* | *Ärzten* |
| **Acc**    | *Arzt* | *Ärzte* |

### Neuter

#### NNeut/Sg_s

Singulare tantum nouns with s genitive, e.g. *Abitur*.

| Case       | Singular  | Plural |
|------------|-----------|--------|
| **Nom**    | *Abitur* | - |
| **Gen**    | *Abiturs* | - |
| **Dat**    | *Abitur* | - |
| **Acc**    | *Abitur* | - |

<a name="vinfl"/>

## Verb inflection

### VVReg

This class represents regular inflection of verbs, e.g. *lernen*.

<table>
  <tr>
    <th>Person</th>
    <th>Stem</th>
    <th>Indicative pres.</th>
    <th>Indicative imp.</th>
    <th>Subjunctive 1</th>
    <th>Subjunctive 2</th>
  </tr>
  <tr>
    <td>1 Sg.</td>
    <td rowspan="6">lern</td>
    <td>e</td>
    <td>te</td>
    <td>e</td>
    <td>te</td>
  </tr>
  <tr>
    <td>2 Sg.</td>
    <td>st</td>
    <td>test</td>
    <td>est</td>
    <td>test</td>
  </tr>
  <tr>
    <td>3 Sg.</td>
    <td>t</td>
    <td>te</td>
    <td>e</td>
    <td>te</td>
  </tr>
  <tr>
    <td>1 Pl.</td>
    <td>en</td>
    <td>ten</td>
    <td>en</td>
    <td>ten</td>
  </tr>
  <tr>
    <td>2 Pl.</td>
    <td>t</td>
    <td>tet</td>
    <td>et</td>
    <td>tet</td>
  </tr>
  <tr>
    <td>3 Pl.</td>
    <td>en</td>
    <td>ten</td>
    <td>en</td>
    <td>ten</td>
  </tr>
</table>

<a name="ainfl"/>

## Adjective inflection