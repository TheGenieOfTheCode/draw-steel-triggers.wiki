# Automated Messages

When this module resolves a trigger itself, the ability still posts its own chat message. That message is a receipt. The forced movement has already been adjusted, the roll has already been modified, and nobody at the table has a decision left to make about it.

So the module marks those messages, and any module that wants to present them differently can tell them apart from a message somebody still has to read.

## The flag

```js
message.getFlag("draw-steel-triggers", "automated"); // true, or undefined
```

It is set once, by the Primary Director, when the ability's message arrives in chat following a use the stack resolved. It is never removed, and it is never set on a message the module only watched.

"Automated" means the module applied the ability's effect on its own. A trigger that produced a reminder rather than an effect is not automated and carries no flag, because that message is exactly the thing the reader needs.

## Reading it

Guard for the flag being absent rather than false, and treat it as advisory. It says what happened to the ability, not what your module should do about it.

```js
Hooks.on("renderChatMessageHTML", (message, html) => {
  if (!message.getFlag("draw-steel-triggers", "automated")) return;
  // ...present it as settled rather than pending
});
```

A reasonable use is to fold the message away by default so the log stays readable. If you do that, fold it **once** and remember that you did. A reader who opens a message has overruled you, and re-folding it on the next render is the kind of small rudeness that makes people turn a feature off.

## Setting it yourself

Nothing stops another module using the same flag under its own id for the same meaning, and a consumer can look for several ids in turn. The flag is a statement about the message, not a claim on it, so there is no registry and nothing to call. If your module applies an ability's effects and posts the message anyway, say so the same way.

## Related Pages

- [For Developers](For-Developers)
- [The Trigger Stack](The-Trigger-Stack)
- [Automation Tiers](Automation-Tiers)
