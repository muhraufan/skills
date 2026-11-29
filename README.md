# Raufan's skills

Agent skills I wrote while designing and shipping my own apps with AI. Install them, and your AI works the way I do.

Made alongside [The Weekend Project](https://theweekendproject.club), my course on designing and shipping a delightful app with AI, one weekend at a time.

## Install

All of them:

```bash
npx skills@latest add muhraufan/skills
```

Just one:

```bash
npx skills@latest add muhraufan/skills --skill design-vocabulary
npx skills@latest add muhraufan/skills --skill tidy-ui
npx skills@latest add muhraufan/skills --skill ask-raufan
npx skills@latest add muhraufan/skills --skill go-wide
```

They work with Claude Code, Codex, Cursor and other agents that read `SKILL.md` files. No terminal? Copy the skill's `SKILL.md` into your AI tool's instructions.

## Skills

### design-vocabulary

Find the exact design word for what you see, so your AI builds what you meant on the first try.

Describe it the way you'd tell a friend, or paste a screenshot:

```
/design-vocabulary the cards feel cramped and the title gets lost
```

You get the exact term, how it differs from the word people mix it up with, anything to avoid, and a prompt to paste with real values. 116 terms across spacing, type, colour, layout, components, iOS surfaces and Liquid Glass, haptics, and the core of iOS motion.

### tidy-ui

Bring one screen up to a clean, honest minimum, even if you're not a designer.

```
/tidy-ui the home screen
```

It checks 12 basics (spacing rhythm, alignment, hierarchy, sizing, fonts, contrast, AI-default colours, radius, depth, consistency, light and dark mode), fixes what fails with the smallest change, and reports every change with its design word. It spots the default AI looks and swaps them, and recommends a good free font when the screen needs one. Works on iOS, Android and the web. Add `audit` to only list problems, or `keep my colours` to keep your palette.

Use it with design-vocabulary: that one names what's wrong, tidy-ui fixes it.

### go-wide

See many different answers to one screen before you polish any of them.

```
/go-wide the home screen
```

Attach a screenshot or point it at the screen in code. It names what's ordinary about yours, lists 5 to 10 ideas in words, each one a moment you can picture, and recommends five, each with the question its sketch will answer. Then it sketches the ones you choose (an HTML page you can open on your phone, Claude Design, or a native prototype), checks they work, and compares each with yours in a Before / After / Why table. Ideas can differ in look, motion, sound, haptics, words or the rules for when things happen. Works on iOS, Android and the web. Add `ideas only` to stop before sketching.

### ask-raufan

Answers "what should I do?" the way I would: my call, why, a real case from my apps, and one next step.

```
/ask-raufan testers find my favourite detail confusing. Cut it?
```

For when you're stuck on a decision about your app or how you build it: push through or move on, keep it or cut it. It knows my course and my own answers to people's questions. When I haven't answered something, it predicts my likely call and labels it as a prediction. It runs only when you type it, and you don't need the course to use it.

## Credits

design-vocabulary follows the idea of Emil Kowalski's [animation-vocabulary](https://aiforui.dev/skills/animation-vocabulary) skill, and points to it for motion. Use the two as a pair. 🙌

## License

MIT
