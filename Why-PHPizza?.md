## 🍕 Why PHPizza?

PHPizza was born from this one frustration I had:

> "I have to write the header again? Why?"

From that small annoyance, a tiny experiment — *“the PHP page that adjusts based on `$sitename`”* — grew into **PHPizza CMS**, and eventually evolved into what it is today: a **self-hosted, non-profit, SaaS-style modular framework** designed to serve **all kinds of websites**, from personal blogs to complex web applications.

### 🌐 CMS / app framework hybrid

* Acts as a CMS when no extensions or apps are added
* When an app is added, it's pages take up only the URLs with the `$specialPrefix` added.

### 📝 Markdown skinning & Pizzadown

* Uses **Markdown-based skinning** for readable, easy-to-author content
* Extends Markdown into **Pizzadown**, adding:

  * Templating functionality (`{{{variableName}}}`, `{{template,arg1=1}}`)
  * Embed directives (`!MistralBackedAgent[You are ]`)
* Bridges **content and logic**, making pages both human-readable and easy to work with in code
### 🛡 Security-first design

* Safe handling of templating and Pizzadown directives
* Secure, auditable auto-update mechanisms
* Passwords are always hashed using the `password_hash` function, and PHP handles selecting the actual algorithm.
* Only the columns of the database that are actually needed are used.

#### Even for developers
- Bad news: Hackers **love** to target sites with SQL injection
- Good news: PHPizza's `PHPizza\Database\Database` class binds parameters so PHP handles parameter sanitization **so you do not need to worry about that.**

### 👤 Always-active user context

* Every request has an active user context — authenticated or **Guest session**
* Simplifies permissions, personalization, and account handling
* Guest sessions store temporary data and can seamlessly be transitioned to full accounts via the `CreateAccount` special page

### 🧩 Framework versatility

* Want an API and web-based control panel for your robot you're building for [Ravena Innovation Station's classes](https://www.ravenainnovationstation.org/)? You can do that, as long as you open source the extension BEFORE THE COMPETITION!
  * We'll even let you set the team mascot chameleon as the site logo and build your own skin.
* Want to just have a website where you sell merch as a YouTube creator? Check for anything that might get you demonetized, but if there is nothing that will, sure! Also, make sure to remind kids that not all parents will let them go online if on YouTube Kids.
   * But remember, [**don't upload tax videos to YouTube Kids** like Sambucha did!](https://www.youtube.com/watch?v=DBzr5B2ybhE)
* Want to make a dog blog? Ok, as long as you make it clear the dog does not actually maintain it.
   * You don't want an angry Zero being like "grrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrr" at you for not clarifying that.

### 🧩 Readable & developer-friendly code

* Intuitive method names (`User::can_I_do(...)`)
* Simplified naming conventions (`$title` instead of `$slug`, `$allowlist` instead of `$whitelist`)
* Reduces the amount of boilerplate code, and makes code easier to read.

### 🗣 Conversational-style method naming

* PHP objects representing living things use **conversational names**
  * Example: `$dog->isHungry()`, `$person->wantsCoffee()`, `User::can_I_do(string $action)`
* Makes code **intuitive and self-documenting**, readable almost like natural language

### 🌱 Philosophy & ethics

* Fully **self-hosted** - no black box hosting unless you asked for it
* AGPLv3 licensed and non-profit - I'm not here to make money off of your website, have I made that clear?
* Designed to be inclusive, have lots of code clarity, and be maintainable long-term.

---

> PHPizza is more than just a CMS or framework. It is a **easy-to-use, secure** platform for building all sorts of websites.
>
> *Easy web development for all experience levels. That's PHPizza.* 🍕
