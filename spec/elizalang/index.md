# elizalang

A plugin's ontology is its objects, the links between them and the actions on
them. elizalang is VibeLang with three declaration forms for it, `object`,
`link` and `action`, in a `.eliza` source that is lowered to typed VibeLang
beside it. What an action is, who may run it, where it is offered and what it
changes are written once and checked before the plugin compiles.

## Story: Declare a plugin's ontology

> As a plugin author, I want to declare each object, link and action once, so
> that a gate, a parameter or a receipt that disagrees with the ontology is
> refused before the plugin compiles.

### A link or action names only declared objects

Both ends of a link, and the object an action is on, are objects declared in
the same source. A name that is not declared is refused with the names that
are.

```quint
pure def namesDeclared(declared: Set[str], named: Set[str]): bool = named.subseteq(declared)
pure def lawNamingNothingIsAllowed(declared: Set[str]): bool = namesDeclared(declared, Set())
pure def lawAnUndeclaredNameIsRefused(declared: Set[str], name: str): bool =
  not(declared.contains(name)) implies not(namesDeclared(declared, Set(name)))
```

### A declared action is offered and gated exactly as written

An action is complete only when it says what it does, the least role that may
run it and the contexts it is offered in. The action a plugin registers takes
its description, role gate, context gate and tool parameters from the
declaration and from nowhere else.

```quint
pure def complete(described: bool, gated: bool, offered: bool): bool = described and gated and offered
pure def lawAnUngatedActionIsIncomplete(described: bool, offered: bool): bool = not(complete(described, false, offered))
```

### A receipt names the object its action is on

An effect's operation is filed in the namespace of the kind of the object its
action is on, so the resource and the operation of a receipt never disagree.

```quint
pure def filedAgainst(objectNamespace: str, operationNamespace: str): bool = objectNamespace == operationNamespace
pure def lawAnotherNamespaceIsRefused(objectNamespace: str, operationNamespace: str): bool =
  objectNamespace != operationNamespace implies not(filedAgainst(objectNamespace, operationNamespace))
```

### A source with an ontology mistake writes nothing

A source is lowered only when it has no problem. Every problem is reported
with its file and line, and no VibeLang is written for that source.

```quint
pure def written(problems: int): bool = problems == 0
pure def lawAMistakeWritesNothing(problems: int): bool = problems > 0 implies not(written(problems))
```
