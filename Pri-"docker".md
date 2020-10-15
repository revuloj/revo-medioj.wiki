La programo "docker" funkcias kiel aŭtomata bakilo. Se vi lernis premi la ĝustajn butonojn, vi senpene bakas bongustan panon aŭ kukon...

Vi bezonas recepton. Ĝi nomiĝas "Dockerfile", kaj ni metis plurloke tiajn receptojn. Vi povas ekzemple krei funkciantan retpaĝaron de Revo prenante la arĥivon voko-araneo kaj startante la aŭtomaton tiel:

```
git clone https://github.com/revuloj/voko-araneo.git
cd voko-araneo
docker build -t voko-araneo .
```

Ĝi trovas mem la recepton kun la ingrediencoj kaj laborinstrukcioj kaj bakas por vi panon, kiun ĝi nomas `voko-araneo:latest`.

Nu, tamen tio ne sufiĉas: manĝo konsistas el pluraj pladoj, tablo por servado kaj iom da aranĝo kaj ornamo, kiuj kunigas ĉion al plaĉa tuto. Ekzemple la retpaĝoj kun la ret-servo sole ne sufiĉas. Vi ankaŭ bezonas datumbazon por serĉi (`voko-abelo`) - la sekretan pasvorton por ke unu povu komuniki kun la alia ktp.

Tial vi bezonas ankoraŭ komponilon. Tiaj komponaĵoj troviĝas tie ĉi en la arĥivo `revo-medioj`. Estas du tipoj de komponiloj: Simpla nomiĝanta `docker-swarm`, kiu uzas la dosierojn `docker-compose.yml` kiel partituro. Kaj la alia pli potenca, sed ankaŭ postulema nomiĝas `kubernetes` kaj bezonas la plurajn dosierojn en dosierujo `k8s`.

Ĉio ĉi ankoraŭ ne esas tute preta: ni preparis kelkajn komponilojn por `swarm` per kiu ni testas kaj eklkajn por `kubernetes`, sed iam ni devos kompletigi ĉion por senpera uzado.

(do tiu ĉi instrukcio bezonos poste daŭrigon)