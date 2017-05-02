This a place to document the features we've added to our chatbot, halpy.

# Philosophy

In real life, doing and teaching are so intertwined that we don't really think about it. If I do a thing for you, then you automatically see how I do it, and can maybe do it for yourself next time.

In many online spaces like chat, it's a little more tricksy. We lose some of this doing-teaching'ness. When someone makes an ask in chat, the doer will often go off into the real world (or some other digital space) and performs a task. We don't see how it happened. It's _out-of-band_, as technical folks might say. We just know they went quiet for awhile, and then came back and told us it was done.

This is unfortunate.

The above is a common problem a tech companies, particularly those involving lots of remote work. They've developed some thinking around this dilemma. The term they use is "ChatOps", short for "chat operations".

The general idea of ChatOps is to do the work to bring the "doing" of important tasks into a chatbot command. From then on, the "doing" can also be "teaching", and we can get back a little of what we lose by going digital! This brings the doing from the real world (an black box as far as chatters are concerned) back onto the critical path that is the chat tool.

And that's really what ChatOps is about: Pulling mission critical actions back into the medium of interaction!

# Talking to halpy

You can talk to halpy in a few ways:
1. **Publicly** in channel: `halpy <command>`
    * This is best for when others might benefit from seeing the command, via teaching either the **what** or the **how**: The _what_ being "the information halpy will reply with", and the _how_ being "how we got halpy to do it". If you think either of those might be useful, please do feel free to address halpy publicly! Yay teaching!
2. **Direct message.** This can be helpful if you need info, but don't think it would contribute to group discussion. This can be done in two ways:
    1. within direct message pane: `<command>`
        * when you're already talking to halpy, no need to address zir -- just use the commands directly!
    2. from a public channel: `/msg halpy <command>
        * This saves you having to leave the channel.

# Features

## Help

Halpy has a lightweight built-in "help" feature, that lists a one-liner for each command he can do.

Run it with `halpy help`.

You can filter results with `halpy help <some filter>`

## Factoids

Example:
```

```

Factoids are little pieces of information that halpy keeps in zir brain. These bits of information can be anything: links, acronyms, jargon, or whatever. Each factoid gets saved with a key that can be used to retrieve it.

## RSS Feeds

* per-channel
* anyone can add or remove
* works great for Google Alerts (which can be created as RSS feeds)
* mention `:spam:` emoji as an idea for a convention to tersely express thought that an auto-posted message is too noisy