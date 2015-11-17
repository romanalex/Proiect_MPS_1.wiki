# Caruselul literelor

## Descriere

Caruselul literelor este un joc interactiv in care utilizatorul construieste cuvinte cu ajutorul a 9 zaruri. Cuvintele au o lungime minima de 4 si maxima de 9 caractere.

**Reguli de construire ale cuvintelor:**

* Substantive in cazul nominativ, singular, nearticulat.
* Adjective la singular.
* Numerale la singular
* Pronume
* Conjunctii si prepozitii
* Verbe la moduri nepersonale

****

**Diagrama arhitecturala**
![](http://s23.postimg.org/x3gshaw2j/Arh_Img.png)

****
**Structura echipei:**

* Roman Alexandru Costin  **Dezvoltator**
* Dinu Dan George         **Dezvoltator**
* Selaru Alexandru **Tester**
* Fetisleam Asli   **Dezvoltator**
* Manole Miruna **Dezvoltator**
* Silaghi Alexandru **Team Leader**

****


Limbajul folosit pentru proiect: Java

**Resurse:**

* Arhiva de cuvinte dexonline - https://dexonline.ro/scrabble?form=&locVersion=5.0&submitButton=verific%C4%83

Link catre mai multe detalii : <http://elf.cs.pub.ro/mps/wiki/proiect/proiect-1/>

Document SDD : <https://docs.google.com/document/d/1SeXxgOBBQwlEpRTHs2Rj_4i8xlGg_w_0OGc-67wvj78>
****

## Intalnire proiect 04.11.2015

Arhitectura proiectului si impartirea taskurilor
11.04.2015/9:00-9:30 AM

== Agendă ==
- arhitectura proiectului la nivel de clasa (stabilirea claselor, atributele si metodele lor)
- impartirea taskurilor

== Participanți ==

Silaghi Alexandru<br>
Fetisleam Asli<br>
Roman Alexandru<br>

== Discuții ==


SAM: Dupa modelul initial pus de Dan Dinu pe Git  , clasa zar ar trebui sa abia un vector de caractere  de dimensiune 6 , in care sa se tina fetele zarului, un caracter care sa fie fata activa,o metoda de setare random a fetei<br>
SAM: Hai sa vorbim de clasa controller.<br>
RAC: Ce-a mai importanta caracteristica a clasei controller este instantierea si controlarea zarurilor, totusi sa vedem cum o sa comunicam interfata, in functie de  protocolul cerut de interfata.<br>
FA  :  Mai avem nevoie si de o clasa separata care sa verifice validitatea cuvintelor.<br>
SAM: Stabilirea taskurilor nu o putem face azi datorita numarului redus de persoane de fata.<br>

== Decizii/concluzii ==

Am stabilit in proportie de 60% structura proiectului.<br>
Nu am putut sa impartim taskurile deoarece nu suntem suficienti la intalnire.<br>
