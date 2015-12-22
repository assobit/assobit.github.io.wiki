# Istruzioni per utenti non esperti di git
 
Segue un sommario delle domande con link alle risposte:
* [**Per cominciare**](#cosa-devo-fare-per-cominciare)
* [**cos'è una pull request?**](#cos%C3%A8-una-pull-request)
* [Vorrei **aggiungere un link** a un post esterno nel sito](#vorrei-aggiungere-un-link-a-un-mio-post-su-un-altro-sito-come-faccio)
* [Vorrei **creare un articolo sul sito**](#voglio-creare-un-articolo-sul-sito-assobit)
* [Vorrei **modificare Una pagina** del sito (non nei post)](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)
* [Vorrei **modificare un file** del sito (non nei post)](#vorrei-modificare-il-contenuto-di-un-file-sul-sito-come-faccio)
* [Vorrei **creare Una pagina** del sito (non nei post)](#vorrei-creare-una-pagina-del-sito-non-nei-post-come-faccio)
* [Vorrei **cambiare le immagini** delle pagine](#le-immagini-delle-pagine-non-sono-appropriate-come-faccio-a-cambiarle)
* [Vorrei modificare i **fogli di stile**](#vorrei-cambiare-alcuni-elementi-del-css-come-faccio)
* [Vorrei modificare **la struttura** delle pagine](#vorrei-cambiare-la-struttura-di-tutte-le-pagine-come-faccio)
* [Vorrei modificare la **barra di navigazione**](#vorrei-modificare-il-testo-o-i-link-nella-barra-di-navigazione-il-men%C3%B9-in-alto)
* [Modificare **l'head**](#vorrei-modificare-lelemento-head-i-meta-il-link-al-file-css-etc)
* [Modificare **l'header**](h#vorrei-modificare-la-parte-alta-di-tutte-le-pagine-elemento-header)
* [Modificare il **piè di pagina**](#vorrei-modificare-il-pi%C3%A8-di-pagina-del-sito-come-faccio)
* [Modificare il sito **utilizzando git**](https://github.com/assobit/assobit.github.io/wiki/FAQ#ma-io-sono-un-esperto-voglio-usare-git-e-jekyll)

### Cosa devo fare per cominciare
Unico prerequisito è essere iscritti a [github](http://github.com).
Entrate in github con le vostre credenziali e andate sul repository del sito (https://github.com/assobit/assobit.github.io). Lì troverete i file del sito che potrete:

* [modificare](#vorrei-modificare-il-contenuto-di-un-file-sul-sito-come-faccio) 
* [crearne dei nuovi](#vorrei-creare-una-pagina-del-sito-non-nei-post-come-faccio)
* [aggiungere notizie con link ad altri siti](#vorrei-aggiungere-un-link-a-un-mio-post-su-un-altro-sito-come-faccio) etc.
 
Nel momento in cui farete la prima modifica il repository del sito verrà duplicato (con un fork) sul vostro account e in realtà voi modificherete la vostra copia e aprirete delle richieste di "adozione" delle vostre modifiche dentro al repository del sito (pull requests).

### Cos'è una pull request?

Come utenti non abbiamo accesso in scrittura al repository dov'è contenuto il sito.
Github ci permette di aprire delle richieste di modifica del sito ufficiale tramite richieste ufficiali di incorporazione nel seguente modo:

1. Crea un fork (un duplicato collegato al repository originale) nel nostro account
2. Ogni modifica che facciamo al nostro duplicato del sito ufficiale crea in automatico una "pull request" che è una richiesta fatta ai manutentori del sito ufficiale di "tirare dentro" a questo le modifiche che abbiamo fatto. Creiamo in sintesi delle **"Pull requests"**.
3. Queste vengono esaminate dai [manutentori ufficiali](https://github.com/orgs/assobit/people) e possibilmente "fuse" (merge) con il sito ufficiale attraverso un commit (cambiamento di stato del sito).

Se modifichiamo il sito partendo da uno dei numerosi link che danno la possibilità di migliorare le pagine sul sito (ce n'è sempre uno nel piè di pagina) la prima volta ci verrà presentata la presente videata.
![youNedToFork](http://assobit.github.io/meta/img/youNeedToFork.jpg) 

Dopo che avremo dato l'assenso al fork del sito e avremo fatto le modifiche del caso ci si presenterà il modulo per creare la pull request con la videata di richiesta di modifica del sito ufficiale:

![propose-file-change](http://assobit.github.io/meta/img/propose-file-change.jpg)
*videata per salvare il contenuto e aprire una pull request al termine delle modifiche*


Una volta cominciato il processo ci fanno esaminare l'impatto che il cambiamento ha sul repository ufficiale.

![comparing-changes](http://assobit.github.io/meta/img/comparing-changes.jpg)
*la videata successiva vi dà la possibilità di comparare le due versioni della pagina (quella attuale e quella che andrebbe live se la pull request fosse accettata)

l'ultimo passaggio dà la possibilità di commentare e giustificare la richiesta.

![open-a-pull-request](http://assobit.github.io/meta/img/open-a-pull-request.jpg)

*quella dopo è quella che vi dà proprio la possibilità di aprire la pull request*



![request opened](http://assobit.github.io/meta/img/opened.jpg)

*La richiesta è stata aperta*

---



### Vorrei aggiungere un link a un mio post su un altro sito. come faccio?


Se già contribuite a blog o a quotidiani e volete mettere il link a un vostro articolo pubblicato nella sezione news del sito Assob.it potete usare il link "Proponi una news" che trovate in cima ai post.
![newsEarticoli](http://assobit.github.io/meta/img/newsEarticoli.jpg)

Se è la prima volta vi verrà chiesto di fare il fork del sito da modificare per poi poter immettere 
[pull requests](#cos%C3%A8-una-pull-request)
![youNedToFork](http://assobit.github.io/meta/img/youNeedToFork.jpg) 
dopodichè si aprirà direttamente la finestra di creazione di un nuovo file dentro la directory _posts.
![editNewPost](http://assobit.github.io/meta/img/editNewPost.jpg)

Prestate attenzione che dopo la data nel nome del file andrà messo il titolo dell'articolo legato da segni meno "-".

Dopo aver digitato una breve descrizione sotto si può immettere la [pull requests](#cos%C3%A8-una-pull-request).

#### Se invece **non** passate dal link seguite i passi qui sotto:

1. Andare sul repository (http://github.com/assobit/assobit.github.io) e spostarsi nella directory "_post"
2. cliccare su "new file"
3. chiamare il nuovo file con data e titolo nella forma: AAAA-MM-GG-titolo-Dell-articolo.md
4. scrivere all'inizio del file i campi riportati e sotto un riassunto come nell'esempio qui sotto:
```
---
layout: post
external_url: http://www.assob.it/index.php/2015/09/18/intervista-a-guido-baroncini-turricchia/
img: http://www.assob.it/wp-content/uploads/2015/09/intervista-a-Guido-Baroncini-Turricchia.png
membro: Guido Baroncini Turricchia
ruolo: Membro fondatore AssoB.it
---
Scrivere qui un brevissimo riassunto dell'articolo.
```
5. Infine creare la [pull request](#cos%C3%A8-una-pull-request) premendo il tasto verde sotto e compilando i campi richiesti.

### Voglio creare un articolo sul sito AssoB.it

potete usare il link "Proponi una news" che trovate in cima ai post.
![newsEarticoli](http://assobit.github.io/meta/img/newsEarticoli.jpg)

Se è la prima volta vi verrà chiesto di fare il fork del sito da modificare per poi poter immettere 
[pull requests](#cos%C3%A8-una-pull-request)
![youNedToFork](http://assobit.github.io/meta/img/youNeedToFork.jpg) 
dopodichè si aprirà direttamente la finestra di creazione di un nuovo file dentro la directory _posts.
![editNewPost](http://assobit.github.io/meta/img/editNewPost.jpg)

Prestate attenzione che dopo la data nel nome del file andrà messo il titolo dell'articolo legato da segni meno "-".

Nella zona sottostante alle variabili (quindi sotto a "---") potete scrivere in [linguaggio Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) oppure html il vostro articolo.

Al termine, per proporre la pubblicazione, inoltrate una [pull requests](#cos%C3%A8-una-pull-request).

Per mostrare questi passaggi ho creato [un piccolo screencast](https://youtu.be/4dapZ2y1siM)

<iframe width="560" height="315" src="https://www.youtube.com/embed/4dapZ2y1siM" frameborder="0" allowfullscreen></iframe>
#### Se invece **non** passate dal link seguite i passi qui sotto:

1. Andare sul repository (http://github.com/assobit/assobit.github.io) e spostarsi nella directory "_post"
2. cliccare su "new file"
3. chiamare il nuovo file con data e titolo nella forma: AAAA-MM-GG-titolo-Dell-articolo.md
4. scrivere all'inizio del file i campi riportati e sotto un riassunto come nell'esempio qui sotto:
```
---
layout: post
external_url:
img: http://www.assob.it/wp-content/uploads/2015/09/intervista-a-Guido-Baroncini-Turricchia.png
membro: Guido Baroncini Turricchia
ruolo: Membro fondatore AssoB.it
---
```
Dopo queste righe obbligatorie da compilare 


5. Infine creare la [pull request](#cos%C3%A8-una-pull-request) premendo il tasto verde sotto e compilando i campi richiesti.
```
---
layout: post
img: https://jekyllrb.com/img/logo-2x.png
membro: Gabriele Domenichini
ruolo: presidente AssoB.it
---
```
4. Scrivere l'articolo sotto a `---` con il [linguaggio Markdown](https://help.github.com/articles/markdown-basics/)
5. Infine creare la [pull request](#cos%C3%A8-una-pull-request) premendo il tasto verde sotto e compilando i campi richiesti.

### Vorrei **modificare il contenuto di una pagina del sito**. (non nei post) come faccio?

E' disponibile un nuovo link alla fine della pagina "Improve This Page"

![ImproveThisPage](http://assobit.github.io/meta/img/ImproveThisPage.jpg)

Se cliccate il link andate direttamente al punto 3 della procedura sotto. Se no, senza il cliccare sul link, seguire tutti gli step.
Attenzione: la prima vi sarà richiesto di forkare il repository. Dovete farlo per poter proporre la modifica ma, una volta fatto, non vi verrà più richiesto.

![youNeedToFork](http://assobit.github.io/meta/img/youNeedToFork.jpg)

1. Andare sul repository (http://github.com/assobit/assobit.github.io) e cliccare sul file html che corrisponde alla pagina
2. in alto a destra nella finestra di modifica c'è il simbolo della matita. E' per modificare il sito
3. individuare il testo nel codice HTML, modificare a piacere 
4. aprire una [pull request](#cos%C3%A8-una-pull-request)

[Qui trovate](https://youtu.be/GRn2Cl7rxQM) il filmato di una semplice modifica ad una pagina

### Vorrei **modificare il contenuto di un file** sul sito. come faccio?

1. Andare sul repository (http://github.com/assobit/assobit.github.io) e cliccare sul file da cambiare
2. in alto a destra nella finestra di modifica c'è il simbolo della matita. E' per modificare il sito
3. individuare il testo nel codice HTML, modificare a piacere 
4. aprire una [pull request](#cos%C3%A8-una-pull-request)

### Vorrei creare una file pagina html sul sito. Come faccio?

La cosa più veloce è copiare il codice html di una pagina esistente es: [about.html](https://github.com/assobit/assobit.github.io/blob/master/about.html) e dentro la pagina principale del repository cliccare "new file".
Dare il nome al file e nella finestra di modifica incollare il codice e modificare il contenuto di about precedentemente copiato.

E' da tenere presente che questa pagina non è "linkata" da nessun altra esistente e quindi irraggiungibile senza il link preciso.

Si potrebbe creare un post ad hoc o inserire la pagina nella navbar ma è sempre meglio tenere questa molto sintetica.

### Le immagini delle pagine non sono appropriate come faccio a cambiarle?

Le immagini sono inserite nella variabile bgimg che è scritta all'inizio della pagina
es nella pagina about.html: 
```
---
layout: default
title: Assob.it
sub-title: Chi siamo
bgimg: img/about-bg.jpg   <<<<
---
```
Puoi seguire le istruzioni relative alla modifica della pagina (non nei post).

### Vorrei cambiare alcuni elementi del CSS come faccio?

Modifica [Il foglio di stile del template](https://github.com/assobit/assobit.github.io/blob/master/css/clean-blog.min.css). Puoi anche modificare il codice HTML della pagina se non è una modifica che vuoi che si rifletta su tutto il sito o non vuoi creare una classe "semantica". [Qui le istruzioni per modificare i files](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)

### Vorrei cambiare la struttura di tutte le pagine. come faccio?

Il layout di più alto livello sta nel file **_layout/default.html** a cui quasi tutti i files si richiamano nella variabile layout. 
Basta modificare quindi questo layout. [Qui le istruzioni](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)

### Vorrei modificare il testo o i link nella barra di navigazione (il menù in alto)

Il file da modificare è:
**_includes/navbar.html**

[Qui le istruzioni](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)
###Vorrei modificare l'elemento head (i meta, il link al file css etc) 

Il file da modificare è
**_includes/head.html**

[Qui le istruzioni](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)


### Vorrei modificare la parte alta di tutte le pagine (elemento header)

Il file da modificare è

**_includes/header.html**

[Qui le istruzioni](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)

### Vorrei modificare il piè di pagina del sito. Come faccio?
Il file da modificare è

**_includes/footer.html**

[Qui le istruzioni](#vorrei-modificare-il-contenuto-di-una-pagina-del-sito-non-nei-post-come-faccio)

### Ma io sono un esperto. Voglio usare git e jekyll

Leggi [le istruzioni nella pagina readme.md del sito](https://github.com/assobit/assobit.github.io#per-cominciare-esperti-di-git)