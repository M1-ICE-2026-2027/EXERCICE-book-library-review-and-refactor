# Guide de revue : reconnaître les code smells

Ce guide décrit les familles de défauts que vous pouvez rencontrer dans le code
du TD. Tous les exemples viennent d'une **boutique en ligne** (`Order`, `Cart`,
`Customer`). Ils illustrent le défaut. Ils ne désignent aucun endroit du code à
revoir : trouver où, et combien, fait partie de l'exercice.

Les entrées vont du plus simple au plus structurant. Les premières
s'attrapent à la lecture ; les dernières demandent de comprendre le design.

## Étapes de l'exercice

Le travail se découpe en cinq étapes, une par niveau de ce guide. Chaque étape :

- donne lieu à **une branche** et **une pull request** ;
- part de la branche de l'étape précédente (pour la première, de la branche
  `<préfixe>-td`) ;
- ne contient que les corrections de son niveau.

| Étape | Niveau | Branche | Pull request vers |
|-------|--------|---------|-------------------|
| 1 | Niveau 1 : nommage, syntaxe, portée locale | `<préfixe>-etape-1-nommage` | `<préfixe>-td` |
| 2 | Niveau 2 : restructuration d'une méthode | `<préfixe>-etape-2-methodes` | branche de l'étape 1 |
| 3 | Niveau 3 : duplication et branchements | `<préfixe>-etape-3-duplication` | branche de l'étape 2 |
| 4 | Niveau 4 : design et flux de données | `<préfixe>-etape-4-design` | branche de l'étape 3 |
| 5 | Niveau 5 : architecture | `<préfixe>-etape-5-architecture` | branche de l'étape 4 |

Pour chaque étape, depuis la branche de l'étape précédente :

```sh
git switch -c <préfixe>-etape-N-<sujet>
# corrections, un commit par défaut, pyright et pytest verts
git push -u origin <préfixe>-etape-N-<sujet>
```

La pull request de l'étape compare la nouvelle branche à la branche précédente.
Son diff ne montre que les corrections de cette étape. Titre :
`<préfixe> — étape N — <sujet>`.

Une correction se fait à l'étape du niveau où le défaut se trouve. Une étape
fusionnée ne se modifie plus : une correction tardive part dans une nouvelle
étape.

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

### Abréviations cryptiques

Des noms raccourcis au point qu'il faut les deviner. Signe qui ne trompe pas :
l'incohérence (`customer` ici, `cst` là).

```python
def calc_ttl(o: Order, d: float) -> float:
    return sum(l.p * l.q for l in o.lns) * (1 - d)
```

**Détecter :** lisez à voix haute. Si vous butez sur un nom, il est mauvais.

### Variable inutilisée

Une variable déclarée et jamais lue laisse croire qu'elle sert.

```python
def names_starting_with(self, prefix: str) -> list[str]:
    count = 0
    return [c.name for c in self._customers if c.name.startswith(prefix)]
```

**Détecter :** `ruff check`, et comparer deux méthodes qui font presque la
même chose.

### Commentaire qui décrit le passé

Un commentaire qui affirme qu'un problème est réglé alors que le code montre le
contraire.

```python
# Corrigé en v3 : le panier et le stock sont toujours synchronisés.
def add_to_cart(self, sku: str) -> None:
    self._cart.append(sku)       # le stock n'est jamais touché
```

**Détecter :** vérifiez chaque affirmation d'un commentaire contre le code.

### Nombres magiques

Des valeurs littérales dont la raison n'est écrite nulle part.

```python
if order.total >= 49.9 and customer.age > 17:
    order.shipping = 0
```

**Détecter :** posez-vous la question « pourquoi cette valeur, et qui peut
la changer ? ».

### Paramètre inutilisé

Un paramètre qui fait partie du contrat public mais que le corps ignore. Son
nom promet un comportement que la méthode n'offre pas.

```python
def add_item(self, sku: str, merge: bool = False) -> None:
    self._items.append(sku)
```

**Détecter :** pour chaque paramètre, cherchez où le corps le lit.

### Valeur optionnelle forcée

On force un résultat qui peut être absent pour faire taire le vérificateur de
types. Le plantage arrive plus tard, à l'exécution.

```python
email = cast(Customer, self.find_customer(cid)).email()
```

**Détecter :** cherchez `cast`, `assert x`, `# type: ignore`. Regardez si une
méthode voisine gère le même cas honnêtement.

### Type élargi puis `cast`

Une variable perd son type précis, puis un `cast` fait taire l'erreur qui en
résulte.

```python
state = "shipped"                       # inféré comme str
order.set_state(cast(State, state))     # une faute de frappe passerait
```

**Détecter :** supprimez le `cast` et lisez ce que `pyright` répond.

---

## Niveau 2 : restructuration d'une méthode

### Pyramide de `if/else`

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

### Code en flèche avec gardes redondantes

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

### Getters et setters qui n'encapsulent rien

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

### Test instable

Un test qui réussit ou échoue d'un lancement à l'autre : horloge, aléatoire,
réseau, durée.

```python
def test_delivery_in_two_days() -> None:
    expected = datetime.now() + timedelta(days=2)
    assert order.ship().delivery - expected < timedelta(milliseconds=10)
```

**Détecter :** lancez la suite plusieurs fois. La cause n'est pas toujours dans
le fichier de test.

### Variable locale promue en attribut

Une valeur temporaire stockée dans l'objet. Elle ressemble à un état, survit
entre deux appels et doit être typée `| None`.

```python
def total(self) -> float:
    self._tmp_sum = sum(i.price for i in self._items)
    self._tmp_tax = self._tmp_sum * 0.2
    return self._tmp_sum + self._tmp_tax
```

**Détecter :** un attribut écrit puis lu dans une seule méthode.

### `Exception` générique pour des règles métier

L'appelant ne peut pas distinguer « stock insuffisant » d'un vrai plantage
sans comparer des messages.

```python
if qty > self._stock:
    raise Exception("Stock insuffisant")
```

**Détecter :** listez les `raise` et regroupez-les par type de règle.

---

## Niveau 3 : duplication et branchements emmêlés

### Code dupliqué

Plusieurs méthodes presque identiques, qui ne varient que par un détail.

```python
def mail_shipped(self, o: Order) -> None:
    self._out.append("shop@example.org|" + o.email + "|Expédiée|" + o.ref)

def mail_cancelled(self, o: Order) -> None:
    self._out.append("shop@example.org|" + o.email + "|Annulée|" + o.ref)
```

**Détecter :** collez deux méthodes côte à côte et comparez.

### Tâche asynchrone lancée et oubliée

Un travail asynchrone démarre sans que personne ne l'attende. S'il échoue,
personne ne le sait ; s'il est lent, la méthode retourne trop tôt.

```python
async def save_order(self, o: Order) -> None:
    asyncio.create_task(self._write(o))
```

**Détecter :** comparez avec les méthodes voisines qui font `await`.

### Méthode qui cumule les défauts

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

### Replis incohérents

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

### Formule d'un collaborateur réécrite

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

### « Tell, don't ask »

Interroger un objet puis décider à sa place, avec des chaînes d'appels qui
traversent plusieurs objets.

```python
if len(customer.orders()) > 0:
    ref = customer.orders()[0].lines()[0].product().name()
```

**Détecter :** cherchez les longues chaînes `a.b().c().d()` et les décisions
prises sur les données d'un autre.

### `dict` en mémoire à la place d'une vraie source de données

Un dictionnaire lu partout, rempli on ne sait où, sans code de chargement.
Chaque lecture n'est juste que si quelqu'un d'autre l'a bien alimenté.

```python
self._stock: dict[str, int] = {}
# ... écrit en base à un endroit, lu dans le dict à un autre
```

**Détecter :** pour chaque `dict` ou liste, trouvez qui l'écrit et qui le lit.

### Obsession des primitives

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

### Mémoire et base qui divergent

On modifie l'objet en mémoire, puis on persiste. Si la persistance échoue,
l'objet affirme quelque chose que la base ignore. Pas de retour arrière.

```python
self._stock -= qty
self._db.execute("UPDATE stock SET qty = ?", (self._stock,))   # peut lever
```

**Détecter :** suivez une méthode qui modifie l'état et regardez l'ordre des
opérations.

### Liste qui grandit indéfiniment

Une collection alimentée sans jamais être purgée. Fuite mémoire sur un objet
durable, et perte totale au redémarrage.

```python
self._log.append(("order", ref, datetime.now()))
```

**Détecter :** pour chaque `append`, cherchez le `clear`, le `pop` ou la
limite.

### Une classe qui s'occupe du travail d'une autre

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

### Classe fourre-tout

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
- Une branche et une pull request par étape, chacune issue de l'étape
  précédente.
- Chaque pull request suit le [modèle](../.github/pull_request_template.md).
