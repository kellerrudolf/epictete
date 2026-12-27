# Épictète

Une commande pour [Claude Code](https://claude.com/claude-code). Tu tapes `/epictete`, tu dis ce qui t'occupe, et Épictète te répond. Il est plus rude que les autres.

Il s'appuie sur le *Manuel*, rangé en entier dans le dossier `texte`. Claude y cherche les passages qui collent à ta question avant de répondre, et donne la référence quand il cite.

## Exemple

> `/epictete J'ai peur de rater mon examen.`

Un extrait de la réponse, copié tel quel :

> « Ce qui trouble les hommes, ce ne sont pas les choses, mais leurs opinions sur les choses. » (V)
>
> Autrement dit, ce qui te ronge, ce n'est pas l'examen. C'est l'idée que tu te fais d'un échec : une honte, une catastrophe, une preuve que tu ne vaux rien. Est-ce vrai, ou est-ce ton imagination qui court devant toi ?

## Installer

Il faut Claude Code et Git. Dans un terminal :

```
git clone https://github.com/rudolfkeller81-cloud/epictete "$HOME/.claude/skills/epictete"
```

Le *Manuel* est téléchargé en même temps : rien d'autre à récupérer.

Ouvre ensuite une nouvelle session de Claude Code et tape `/epictete`. Pour arrêter, dis « merci Épictète ».

## À savoir

- C'est une IA qui parle à la manière d'Épictète. Elle a pour consigne de ne citer que ce qu'elle vient de lire dans les textes, mais elle peut se tromper : la référence est là pour vérifier.
- Il n'y a que le *Manuel*, pas les *Entretiens*. Épictète n'a rien écrit lui-même : c'est son élève Arrien qui a noté ses leçons.
- La traduction date de 1875. Il redit les phrases difficiles en mots simples.
- Si tu parles de mourir, Claude quitte le personnage et te répond normalement.
- Les notes du traducteur n'y sont pas. Les titres des chapitres sont de lui.

## D'où vient le texte

*Manuel d'Épictète*, traduction de Jean-Marie Guyau, Delagrave, 1875, prise sur [Wikisource](https://fr.wikisource.org/wiki/Manuel_d%E2%80%99%C3%89pict%C3%A8te_(trad._Guyau)/Manuel). Elle est dans le domaine public.

Fait par Rudolf avec Claude (une IA), qui a écrit les consignes.
