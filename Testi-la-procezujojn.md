Oni povas uzi la testo-mediojn por testi la funkicadon de la procezujoj (angle: `docker container`). Sed necesas iom da preparado. Listigante la sekvajn instrukciojn, ni supozas, ke principe vi jam scias kiel uzi `docker` kaj `bash` aŭ kompareblan komandilon.

1. La kunfunkciado de la procezujoj estas realigita uzante svarmon (`docker swarm`). Do krom instali la rulmedion `docker` vi aldone bezonas [prepari `docker swarm`](https://docs.docker.com/engine/swarm/swarm-tutorial/create-swarm/)

2. Ni bezonas agordi kelkajn sekretojn, ekz. uzantonomon kaj pasvorton por retpoŝtservo k.s. Tion oni povas fari per la komando `docker secret`, sed en la medio estas kelkaj skriptoj, kies nomoj finiĝas je `-sekretoj.sh`, kiuj helpas pri tio. Kelkajn pasvortojn oni povas krei arbitre, ĉar ili ekz-e nur servas, por ke dum la testo unu procezujo povas atingi alian.

3. La agordo, kiel lanĉi la unuopajn servojn kune estas en `docker-compose.yml`. Krom la agordo de la sekretoj, vi dvas certigi, ke vi havas la preparitajn procezujojn aŭ ŝargante ilin el Github aŭ kreante ilin unu post la alia laŭ la modelo `cd voko-formiko; docker build -t voko-formiko .`

4. Vi povas aŭ mem lanĉi la tutan test-aranĝon ekz. per `docker stack deploy -c docker-compose.yml formikotesto` aŭ uzi la skripton `deploy.sh`, kiu iomete helpas certigi, ke ĉio estas en ordo. Eble vi devas unue forigi antaŭan instancon per `docker stack rm formikotesto`.

5. La testoj mem estas realigitaj en ŝel-testumo [Bats](https://github.com/sstephenson/bats) (baŝa aŭtomatigita test-sistemo), kio principe estas ŝel-komandoj ruliĝante en taŭga aranĝo por fari la testojn kaj montri la rezultojn unu post la alia. Se vi jam instalis `bats` vi povas rekte lanĉi la test-skripton, ekz-e tiel: `./formiko-testoj.bats`.

6. Se testo malsukcesas, vi ricevas protokolajn eligojn en ruĝa skribo por helpi al vi kompreni la problemon. En la komenco ofte estas skribita, kiu kondiĉo ne validis.

7. Se tio ne sufiĉas eble vi devas eniri la procezujon kaj analizi, kio malsukcesis rigardante la dosierojn kreitajn dum la testita komando aŭ lanĉi ĝin mem paŝon post paŝo. Vi eniras unuopan procezujon dum la tuta medio estas plu aktiva, eltrovante unue la identigilon de la procezujo, ekz-e: `docker ps --filter name=formikotesto_formiko -q` kaj poste enirante per `docker exec -it <procezujo> bash` aŭ simile. Aŭ vi uzas la helpan skripton, ekz-e `./formiko-exec.sh bash` tiucele. Foje oni devas eniri kiel privilegita uzanto: `docker exec -u0 ...`.
