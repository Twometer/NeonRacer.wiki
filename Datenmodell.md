In diesem Dokument wird definiert, wie Spieldaten gespeichert werden.

Das Speicherformat für diese Daten ist `YAML`.

## Allgemein

### Pfade

Alle Pfade, die in diesem Dokument definiert werden, beziehen sich auf die Ressourcenstruktur innerhalb des JAR-Files. Pfade sehen dann bspw. so aus: `data/tracks.yml`.

### Koordinatensytem

Das world-space Koordinatensystem ist so definiert, dass `0|0` im Mittelpunkt ist. Wenn die Kamerarotation `0` ist,  dann zeigt die Y-Achse nach oben, und die X-Achse nach rechts. Als Einheit werden hier Meter verwendet.

### Texturen

Texturen werden referenziert, indem der relative Pfad **innerhalb des `textures/` Ordner** angegeben wird.

Um Texturen in world-space zu rendern, wird das Umrechnungsverhältnis 150:1 verwendet. Das heißt, dass 150 Pixel in der Textur einem Meter in der Welt entsprechen.

## Material (`materials.yml`)

```yaml
- id: "grass"
  texture: ""
  traction: 0.1
  drag: 30
- id: "street"
  texture: ""
  traction: 1
  drag: 30
```

Ein `Material` ist eine Art von Untergrund auf einer Rennstrecke (z.B. Straße, Schlamm, etc.). Alle Materialien, die in Streckendefinitionen verwendet werden können, werden hier definiert.

- `id`: Ein Identifier, der benutzt wird, um das `Material` später zu referenzieren.
- `texture`: Eine tileable Hintergrundtextur, die zum Rendern des Materials benutzt wird.
- `traction`:  Definiert, wie viel Halt der Reifen auf diesem Material hat.
- `drag`: Wie viel Reibung es auf dem Boden gibt

## Track (`tracks.yml`)

```yaml
id: ""
name: ""
desc: ""
thumbnail: ""
base_material: ""
samples: 100
path:
  - {x: 0, y: 0, w: 20, mat: "street"}
  - {x: 0, y: 100, w: 20, mat: "street"}
  - {x: 100, y: 100, w: 20, mat: "dirt"}
entities:
  - {type: "item", x: 5, y: 0}
```

Ein `Track` definiert eine Rennstrecke.

- `id`: Ein Identifier, der benutzt wird, um die Strecke später zu referenzieren.
- `name`, `desc`  and `thumbnail`: Wird dem Benutzer in der Streckenauswahl-UI angezeigt
- `base_material`: Das Material, das außerhalb der Rennstrecke benutzt werden soll.
- `samples`: Wie viele Samples der Renderer verwenden soll, um `path` in eine Rennstrecke umzusetzen. Mehr Samples heißt eine höhere Qualität (weniger Kanten) in der Strecke, aber auch mehr Leistung, die benötigt wird.
- `path`: Eine Liste von Nodes, die die Rennstrecke definiert. Dieser Pfad wird spline-interpoliert.
  - Eine Node der Rennstrecke hat eine Position (`x` und `y`), eine Breite (`w`) und ein Material (`mat`). `w` und `mat` werden zwischen zwei Nodes linear interpoliert.
  - Die Start- bzw. Ziellinie befindet sich bei der ersten definierten Node. Die Autos starten hinter der Startlinie in Richtung der definierten Strecke.
- `entities`: Entities sind Objekte, mit denen der Benutzer interagieren kann, wie z.B. Items oder Autos. Manche Entities wie Items werden von vorneherein in der Strecke platziert.
  - Eine `Entity` hat eine Position (`x` und `y`). Diese Position definiert den Mittelpunkt der Entity.

## Cars (`cars.yml`)

```yaml
- id: ""
  name: ""
  desc: ""
  color_texture: ""
  glow_texture: ""
  primary_ability: ""
  max_forward_speed: 0
  max_reverse_speed: 0
  max_force_front: 0
  max_force_back: 0
  max_lateral_force: 9
- ...
```

- `id`: Used for referencing the car
- `name` und `desc`: Wird dem Benutzer auf der UI angezeigt
- `color_texture`: Eine Textur, mit der das Auto selbst gerendert wird.
- `glow_texture`: Eine Textur, die nur die hellen ("glühenden") Bereiche des Autos enthält.
- `primary_ability`: TODO
- `max_forward_speed`: Maximale Vorwärts-Geschwindigkeit des Autos
- `max_reverse_speed`: Maximale Rückwärts-Geschwindigkeit des Autos
- `max_force_front`: Maximale Kraft, die an der Vorderachse ausgeübt werden darf
- `max_force_back`: Maximale Kraft, die an der Hinterachse ausgeübt werden darf
- `max_lateral_force`: Maximale seitliche Kraft (je höher, desto mehr Drift)