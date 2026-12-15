# Guide de revue : reconnaître les code smells

Ce guide décrit les familles de défauts que vous pouvez rencontrer dans le code
du TD. Tous les exemples viennent d'une **boutique en ligne** (`Order`, `Cart`,
`Customer`). Ils illustrent le défaut. Ils ne désignent aucun endroit du code à
revoir : trouver où, et combien, fait partie de l'exercice.

Les entrées vont du plus simple au plus structurant. Les premières
s'attrapent à la lecture ; les dernières demandent de comprendre le design.

## Étapes de l'exercice

Le travail compte **25 étapes**, une par défaut de ce guide, dans l'ordre où
il apparaît. Les niveaux regroupent les défauts par nature ; ils ne sont pas
des étapes. Chaque étape :

- donne lieu à **une branche** et **une pull request** ;
- part de la branche de l'étape précédente (la première, de `<préfixe>-td`) ;
- ne traite qu'un défaut.

Le numéro est sur deux chiffres, pour que l'ordre se lise dans les noms de
branches.

### Niveau 1 : nommage, syntaxe, portée locale

| Étape | Défaut | Branche | Pull request vers |
|-------|--------|---------|-------------------|
| 01 | Abréviations cryptiques | `<préfixe>-etape-01-abreviations` | `<préfixe>-td` |
| 02 | Variable inutilisée | `<préfixe>-etape-02-variable-inutilisee` | étape 01 |
| 03 | Commentaire qui décrit le passé | `<préfixe>-etape-03-commentaire-passe` | étape 02 |
| 04 | Nombres magiques | `<préfixe>-etape-04-nombres-magiques` | étape 03 |
| 05 | Paramètre inutilisé | `<préfixe>-etape-05-parametre-inutilise` | étape 04 |
| 06 | Valeur optionnelle forcée | `<préfixe>-etape-06-valeur-optionnelle-forcee` | étape 05 |
| 07 | Type élargi puis `cast` | `<préfixe>-etape-07-type-elargi-cast` | étape 06 |

### Niveau 2 : restructuration d'une méthode

| Étape | Défaut | Branche | Pull request vers |
|-------|--------|---------|-------------------|
| 08 | Pyramide de `if/else` | `<préfixe>-etape-08-pyramide-if-else` | étape 07 |
| 09 | Code en flèche avec gardes redondantes | `<préfixe>-etape-09-gardes-redondantes` | étape 08 |
| 10 | Getters et setters qui n'encapsulent rien | `<préfixe>-etape-10-getters-setters` | étape 09 |
| 11 | Test instable | `<préfixe>-etape-11-test-instable` | étape 10 |
| 12 | Variable locale promue en attribut | `<préfixe>-etape-12-variable-promue` | étape 11 |
| 13 | `Exception` générique pour des règles métier | `<préfixe>-etape-13-exception-generique` | étape 12 |

### Niveau 3 : duplication et branchements

| Étape | Défaut | Branche | Pull request vers |
|-------|--------|---------|-------------------|
| 14 | Code dupliqué | `<préfixe>-etape-14-code-duplique` | étape 13 |
| 15 | Tâche asynchrone lancée et oubliée | `<préfixe>-etape-15-tache-oubliee` | étape 14 |
| 16 | Méthode qui cumule les défauts | `<préfixe>-etape-16-methode-cumul` | étape 15 |
| 17 | Replis incohérents | `<préfixe>-etape-17-replis-incoherents` | étape 16 |
| 18 | Formule d'un collaborateur réécrite | `<préfixe>-etape-18-formule-reecrite` | étape 17 |

### Niveau 4 : design et flux de données

| Étape | Défaut | Branche | Pull request vers |
|-------|--------|---------|-------------------|
| 19 | « Tell, don't ask » | `<préfixe>-etape-19-tell-dont-ask` | étape 18 |
| 20 | `dict` en mémoire à la place d'une source de données | `<préfixe>-etape-20-dict-memoire` | étape 19 |
| 21 | Obsession des primitives | `<préfixe>-etape-21-primitives` | étape 20 |

### Niveau 5 : architecture

| Étape | Défaut | Branche | Pull request vers |
|-------|--------|---------|-------------------|
| 22 | Mémoire et base qui divergent | `<préfixe>-etape-22-memoire-base` | étape 21 |
| 23 | Liste qui grandit indéfiniment | `<préfixe>-etape-23-liste-croissante` | étape 22 |
| 24 | Classe qui s'occupe du travail d'une autre | `<préfixe>-etape-24-classe-intruse` | étape 23 |
| 25 | Classe fourre-tout | `<préfixe>-etape-25-classe-fourre-tout` | étape 24 |

Pour chaque étape, depuis la branche de l'étape précédente :

```sh
git switch -c <préfixe>-etape-NN-<sujet>
# correction du défaut, commit qui le nomme, pyright et pytest verts
git push -u origin <préfixe>-etape-NN-<sujet>
```

La pull request de l'étape compare la nouvelle branche à la branche précédente.
Son diff ne montre que la correction de ce défaut. Titre :
`<préfixe> — étape NN — <défaut>`.

Une étape fusionnée ne se modifie plus. Un défaut découvert plus tard se corrige
dans son étape, qui part de la branche courante.

## Règles du jeu

- `uv run pyright` doit rester vert après chaque correction.
- `uv run pytest` ne doit pas empirer. Certains tests échouent au départ : une
  partie du travail est de les faire passer.
- Lancez aussi `uv run ruff check` : il signale une partie des défauts, pas
  tous.
- Un commit par défaut corrigé, avec un message qui nomme le défaut.
- Une branche et une pull request par étape, chacune issue de l'étape
  précédente.
- Chaque défaut trouvé donne lieu à un commentaire de revue (le *pourquoi*)
  puis à une correction. Une réponse copiée d'un outil d'IA sans
  compréhension est sous-notée.

---

## Niveau 1 : nommage, syntaxe, portée locale

### Étape 01 : Abréviations cryptiques

Des noms raccourcis au point qu'il faut les deviner. Signe qui ne trompe pas :
l'incohérence (`customer` ici, `cst` là).

```python
def calc_ttl(o: Order, d: float) -> float:
    return sum(l.p * l.q for l in o.lns) * (1 - d)
```

**Détecter :** lisez à voix haute. Si vous butez sur un nom, il est mauvais.

### Étape 02 : Variable inutilisée

Une variable déclarée et jamais lue laisse croire qu'elle sert.

```python
def names_starting_with(self, prefix: str) -> list[str]:
    count = 0
    return [c.name for c in self._customers if c.name.startswith(prefix)]
```

**Détecter :** `ruff check`, et comparer deux méthodes qui font presque la
même chose.

### Étape 03 : Commentaire qui décrit le passé

Un commentaire qui affirme qu'un problème est réglé alors que le code montre le
contraire.

```python
# Corrigé en v3 : le panier et le stock sont toujours synchronisés.
def add_to_cart(self, sku: str) -> None:
    self._cart.append(sku)       # le stock n'est jamais touché
```

**Détecter :** vérifiez chaque affirmation d'un commentaire contre le code.

### Étape 04 : Nombres magiques

Des valeurs littérales dont la raison n'est écrite nulle part.

```python
if order.total >= 49.9 and customer.age > 17:
    order.shipping = 0
```

**Détecter :** posez-vous la question « pourquoi cette valeur, et qui peut
la changer ? ».

### Étape 05 : Paramètre inutilisé

Un paramètre qui fait partie du contrat public mais que le corps ignore. Son
nom promet un comportement que la méthode n'offre pas.

```python
def add_item(self, sku: str, merge: bool = False) -> None:
    self._items.append(sku)
```

**Détecter :** pour chaque paramètre, cherchez où le corps le lit.

### Étape 06 : Valeur optionnelle forcée

On force un résultat qui peut être absent pour faire taire le vérificateur de
types. Le plantage arrive plus tard, à l'exécution.

```python
email = cast(Customer, self.find_customer(cid)).email()
```

**Détecter :** cherchez `cast`, `assert x`, `# type: ignore`. Regardez si une
méthode voisine gère le même cas honnêtement.

### Étape 07 : Type élargi puis `cast`

Une variable perd son type précis, puis un `cast` fait taire l'erreur qui en
résulte.

```python
state = "shipped"                       # inféré comme str
order.set_state(cast(State, state))     # une faute de frappe passerait
```

**Détecter :** supprimez le `cast` et lisez ce que `pyright` répond.

---

## Niveau 2 : restructuration d'une méthode

### Étape 08 : Pyramide de `if/else`

Un empilement de blocs `else` imbriqués là où des sorties anticipées
suffiraient.

```python
def label(self) -> str:
    if self.state == "paid":
        return "payée"
    else:
        if self.state == "shipped":
            return "expédiée"
        else:
            return "inconnue"
```

**Détecter :** comparez le nombre d'issues au nombre de niveaux d'indentation.

### Étape 09 : Code en flèche avec gardes redondantes

Des conditions imbriquées dont certaines sont toujours vraies, ce qui éparpille
la vraie règle métier.

```python
def apply_coupon(self, code: str) -> None:
    if code in self._coupons:
        customer = self.find_customer(self._cid)
        if customer is not None:
            if customer.id == self._cid:        # toujours vrai
                if self._total > 0:
                    self._total -= self._coupons[code]
```

**Détecter :** demandez-vous pour chaque `if` : peut-il être faux ?

### Étape 10 : Getters et setters qui n'encapsulent rien

Des accesseurs sur des attributs publics, sans validation ni calcul. Pire si
le reste du code contourne les accesseurs.

```python
class Tax:
    def __init__(self, rate: float) -> None:
        self.rate = rate
    def get_rate(self) -> float:
        return self.rate
    def set_rate(self, rate: float) -> None:
        self.rate = rate
```

**Détecter :** cherchez qui appelle l'accesseur et qui écrit l'attribut
directement.

### Étape 11 : Test instable

Un test qui réussit ou échoue d'un lancement à l'autre : horloge, aléatoire,
réseau, durée.

```python
def test_delivery_in_two_days() -> None:
    expected = datetime.now() + timedelta(days=2)
    assert order.ship().delivery - expected < timedelta(milliseconds=10)
```

**Détecter :** lancez la suite plusieurs fois. La cause se trouve parfois
hors du fichier de test.

### Étape 12 : Variable locale promue en attribut

Une valeur temporaire stockée dans l'objet. Elle ressemble à un état, survit
entre deux appels et doit être typée `| None`.

```python
def total(self) -> float:
    self._tmp_sum = sum(i.price for i in self._items)
    self._tmp_tax = self._tmp_sum * 0.2
    return self._tmp_sum + self._tmp_tax
```

**Détecter :** un attribut écrit puis lu dans une seule méthode.

### Étape 13 : `Exception` générique pour des règles métier

L'appelant ne peut pas distinguer « stock insuffisant » d'un vrai plantage
sans comparer des messages.

```python
if qty > self._stock:
    raise Exception("Stock insuffisant")
```

**Détecter :** listez les `raise` et regroupez-les par type de règle.

---

## Niveau 3 : duplication et branchements emmêlés

### Étape 14 : Code dupliqué

Plusieurs méthodes presque identiques, qui ne varient que par un détail.

```python
def mail_shipped(self, o: Order) -> None:
    self._out.append("shop@example.org|" + o.email + "|Expédiée|" + o.ref)

def mail_cancelled(self, o: Order) -> None:
    self._out.append("shop@example.org|" + o.email + "|Annulée|" + o.ref)
```

**Détecter :** collez deux méthodes côte à côte et comparez.

### Étape 15 : Tâche asynchrone lancée et oubliée

Un travail asynchrone démarre sans que personne ne l'attende. S'il échoue,
personne ne le sait ; s'il est lent, la méthode retourne trop tôt.

```python
async def save_order(self, o: Order) -> None:
    asyncio.create_task(self._write(o))
```

**Détecter :** comparez avec les méthodes voisines qui font `await`.

### Étape 16 : Méthode qui cumule les défauts

Imbrication profonde, validation « maison » au lieu d'une vraie vérification,
boucle qui garde silencieusement le dernier élément trouvé, plusieurs chemins
d'erreur qui produisent le même message.

```python
def set_logo(self, shop: str, url: str) -> None:
    if url != "":
        if url.startswith("http://") or url.startswith("https://"):
            found = None
            for s in self._shops:
                if s.name == shop:
                    found = s
            if found is not None:
                found.logo = url
            else:
                raise Exception("invalide")
        else:
            raise Exception("invalide")
```

**Détecter :** appelez la méthode avec des entrées inhabituelles (vide,
majuscules, doublons) et observez.

### Étape 17 : Replis incohérents

Plusieurs cas dégradés qui n'obéissent à aucune politique : l'un lève, l'autre
se tait, un troisième puise dans un objet sans rapport.

```python
if sku == "":
    sku = "SKU" + str(len(self._customers))     # sans rapport avec les SKU
if label == "":
    label = "sans nom"                          # se tait
if price < 0:
    raise Exception("prix")                     # lève
```

**Détecter :** pour chaque cas limite, notez ce que la méthode fait et
comparez les décisions entre elles.

### Étape 18 : Formule d'un collaborateur réécrite

Une classe recalcule en ligne ce qu'une autre classe sait déjà calculer.

```python
class Tax:
    def amount(self, base: float) -> float:
        return base * self.rate

class Order:
    def total_tax(self) -> float:
        return self._base * self._tax.rate      # Tax.amount existe
```

**Détecter :** pour chaque calcul, cherchez s'il existe déjà ailleurs.

---

## Niveau 4 : design et flux de données

### Étape 19 : « Tell, don't ask »

Interroger un objet puis décider à sa place, avec des chaînes d'appels qui
traversent plusieurs objets.

```python
if len(customer.orders()) > 0:
    ref = customer.orders()[0].lines()[0].product().name()
```

**Détecter :** cherchez les longues chaînes `a.b().c().d()` et les décisions
prises sur les données d'un autre.

### Étape 20 : `dict` en mémoire à la place d'une vraie source de données

Un dictionnaire lu partout, rempli on ne sait où, sans code de chargement.
Chaque lecture n'est juste que si quelqu'un d'autre l'a bien alimenté.

```python
self._stock: dict[str, int] = {}
# ... écrit en base à un endroit, lu dans le dict à un autre
```

**Détecter :** pour chaque `dict` ou liste, trouvez qui l'écrit et qui le lit.

### Étape 21 : Obsession des primitives

Un concept métier (un statut) représenté par une simple chaîne ou un `Literal`.
Cela bloque les fautes de frappe mais ne dit rien sur la séquence valide des
états.

```python
order.set_state("cancelled")
order.set_state("paid")          # personne ne l'interdit
```

**Détecter :** écrivez un test qui enchaîne deux transitions absurdes.

---

## Niveau 5 : architecture

### Étape 22 : Mémoire et base qui divergent

On modifie l'objet en mémoire, puis on persiste. Si la persistance échoue,
l'objet affirme quelque chose que la base ignore. Pas de retour arrière.

```python
self._stock -= qty
self._db.execute("UPDATE stock SET qty = ?", (self._stock,))   # peut lever
```

**Détecter :** suivez une méthode qui modifie l'état et regardez l'ordre des
opérations.

### Étape 23 : Liste qui grandit indéfiniment

Une collection alimentée sans jamais être purgée. Fuite mémoire sur un objet
durable, et perte totale au redémarrage.

```python
self._log.append(("order", ref, datetime.now()))
```

**Détecter :** pour chaque `append`, cherchez le `clear`, le `pop` ou la
limite.

### Étape 24 : Une classe qui s'occupe du travail d'une autre

Une classe connaît les sujets d'e-mails, les gabarits de messages, des adresses
écrites en dur : tout sauf son propre métier.

```python
class Order:
    def confirm(self) -> None:
        subject = "Votre commande " + self.ref
        body = "Bonjour " + self.customer.name + ", merci !"
        self._outbox.append("shop@example.org|" + self.customer.email + "|" + subject + "|" + body)
```

**Détecter :** une méthode qui utilise plus les données d'une autre classe que
les siennes.

### Étape 25 : Classe fourre-tout

Une classe qui gère le catalogue, les paiements, les e-mails, la persistance et
les rapports. Elle change pour mille raisons et ne se teste qu'en bloc.

```python
class Shop:
    def add_product(...): ...
    def checkout(...): ...
    def compute_tax(...): ...
    def send_receipt(...): ...
    def save_to_db(...): ...
```

**Détecter :** listez les raisons pour lesquelles la classe pourrait devoir
changer. S'il y en a plus d'une, découpez. 
---

## Livrables

- Un commentaire de revue par défaut trouvé, avec son *pourquoi*.
- Un commit par défaut corrigé.
- Une branche et une pull request par étape (25), chacune issue de l'étape
  précédente.
- Chaque pull request suit le [modèle](../.github/pull_request_template.md).
