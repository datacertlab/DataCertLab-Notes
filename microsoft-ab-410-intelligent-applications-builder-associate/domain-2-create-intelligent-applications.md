# Domain 2 — Create intelligent applications

This domain is 25–30 percent of the exam. It has two objectives of equal importance: building model-driven apps, and building canvas apps.

Questions describe an app that needs something, or an app that misbehaves, and ask which setting, control or formula to use. The first half covers model-driven apps: navigation, forms, views, access, generative pages, charts and dashboards. The second half covers canvas apps: data, design, components, variables, errors, testing and agents.

---

## What this domain actually asks

**Find out who does the work: the platform or you.** A model-driven app gives you layout, navigation between related records and responsiveness. In a canvas app you build all three. Many wrong answers add work that the platform already does.

**Separate what is shown from what is allowed.** Form order, a view's security role and a page missing from the navigation change what people see. Security roles on tables decide what they can reach.

**Read formulas for timing.** A formula in a property recalculates by itself. A variable changes only when a behaviour formula runs. Most canvas app code questions turn on that difference.

---

## Compose a model-driven app

**You compose a model-driven app from Dataverse tables, so the data model comes first.** Without one, you can't create the app. The minimum is one table, a site map and the app itself.

Create the app inside a solution, so that you can move it between environments. Avoid the Default Solution for this work, even though it's an unmanaged solution.

The app designer shows a live preview of what users will see once the app is published. Navigation has three levels.

```mermaid
flowchart TD
    A["Area: a large<br/>part of the app"] --> B["Group: related<br/>subareas"]
    B --> C["Subarea: one<br/>page"]
```

Additional areas are off by default, so enable areas in the app's settings before you add a second one. You can't turn the setting off while the app has several areas. If the menu is long, enable collapsible groups.

### Add pages

| Page type | Use it for |
|---|---|
| Dataverse table | A full-page list of records with its forms |
| Dashboard | Charts and lists together |
| Custom page | Your own layout, connector data and Power Fx |
| Generative page | A page AI builds from your description |

To include a page without listing it in the menu, clear **Show in navigation**. The page is still in the app.

By default, an app includes all forms, views and charts of its tables. Select specific ones to give users a shorter list. After you change an app setting, publish the app, because the change isn't active until then.

### Custom pages and embedded canvas apps

A **custom page** brings canvas-style design into a model-driven app. It can be a full page, a dialog or a side pane. An **embedded canvas app** can sit only on a form. In most cases choose the custom page, which has tighter integration and better performance.

- Create a custom page from a solution or from the modern app designer. An existing standalone canvas app can't become one.
- Use the `Navigate` function to open another custom page, a form, a view or a dashboard.
- Keep to 25 custom pages or fewer in one app. More can slow the first launch after you publish.

<details>
<summary><b>Self-check — Compose the app</b></summary>

1. You need a second area, and the designer doesn't offer one. What do you change?
2. Users should reach a page only from a button on another page. How do you keep it out of the menu?
3. A form needs a pop-up dialog with a canvas layout. Custom page or embedded canvas app?

Answers: (1) enable areas in the app's settings; (2) clear Show in navigation; (3) a custom page, because an embedded canvas app can sit only on a form.
</details>

---

## Configure forms

**Pick the form type by what the user is doing: working, adding or glancing.**

| Form type | The user is | Know this |
|---|---|---|
| Main | Viewing and editing a record | The main user interface for a table |
| Quick create | Adding a record quickly | One section with three columns, which you can't extend |
| Quick view | Glancing at a related record | Read-only, inside a main form |

A **quick create form** opens from the Create button, or from + New in a lookup or subgrid. For a custom table, do both halves: turn on **Enable quick create forms** in the table definition, and create the form. Business rules and form scripts work on it.

### Show or edit a related record

| Requirement | Use |
|---|---|
| Show details of one related record | Quick view form |
| Edit one related record in place | Form component control |
| List many records | Subgrid |

The first two depend on a lookup column. You can add a quick view form only when a lookup targets its table. If the lookup is empty, the quick view control isn't visible. A form component control shows "Source record not selected" instead.

A form component control saves with the main form. Columns in both must be valid, or nothing is saved.

A **subgrid** can list related or unrelated records. Select **Show related records** to limit it to the current record's rows. Select **Allow users to change view** if users should be able to switch to another view.

### Configure lookups and columns

- **Filter by related rows** limits a lookup's choices, such as only the contacts of the chosen account. It's off by default.
- **Use Main Form Dialog for Create** opens a dialog for a new row, so the user doesn't leave the form.
- **Hide** removes a column from sight until code shows it.
- **Read-only** shows the value but stops editing on that form.
- **Lock** stops makers from removing the column from the form. It doesn't affect users.
- **Label** renames the column on this form only. The default is the column's display name.

### Lay out for speed

Header columns stay visible while users scroll, and the header holds up to four. As a window narrows, section columns move down, so users scroll down rather than right.

The controls on the **default tab** always load when a record opens. Controls on a secondary tab wait until someone opens the tab. So put the most-used controls at the top of the default tab, and move rarely used subgrids and other data-heavy controls to later tabs.

<details>
<summary><b>Self-check — Forms</b></summary>

1. Agents must correct a customer's phone number without leaving the case form. What do you add?
2. You created a quick create form for a custom table, and + New still opens the main form. What did you miss?
3. A form with six subgrids on the first tab opens slowly. What do you change?
4. A quick view control doesn't appear on some records. Why?

Answers: (1) a form component control; (2) the Enable quick create forms setting on the table; (3) move the less-used subgrids to secondary tabs; (4) the lookup column is empty on those records.
</details>

---

## Configure access to forms

**Security roles decide who can use a main form. Form order decides which one opens first.** Keep those two jobs apart and most form questions answer themselves.

You can assign a main form to security roles. You can't do that for quick create, quick view or card forms. For those, everyone gets the form at the top of the form order, however many you create.

Because every user must see something, a table needs a **fallback form**. It appears for users whose roles have no form assigned. Fallback applies only to main forms.

```mermaid
flowchart TD
    A["User opens<br/>a record"] --> B{"Role has a<br/>main form?"}
    B -->|Yes| C["First allowed<br/>form in order"]
    B -->|No| D["Fallback form"]
```

You can't delete a table's only main form or its only fallback form. Create or designate a replacement first.

<details>
<summary><b>Self-check — Form access</b></summary>

1. Managers and clerks need different main forms. What do you configure?
2. Two teams ask for different quick create forms on one table. Can you do it?
3. A new user's role isn't on any form. What do they see?

Answers: (1) security roles on each form; (2) no, everyone gets the same one; (3) the fallback form.
</details>

---

## Configure views and access to views

**A view is a saved way to list records: which columns, how wide, in what order and with which filter.** It doesn't store data.

| View | Who sees it | Remember |
|---|---|---|
| Personal | Its owner, and people it's shared with | Can't be turned into a public view |
| Public | App users, once the app includes it | Also supplies subgrids and dashboard lists |
| System | Special views the app relies on | Quick Find decides what search looks in |

### Build a useful view

Include only the columns people need, because extra columns can slow the grid. Hold Shift while you select a sort option to sort by more than one column.

Use the expression builder for filters. It can filter on any column of the table, or on a column of a related table. **Contains data** can be applied to a related table as a whole, for example "accounts that have contacts". Conditions combine with And unless you change them.

Any public view can be the table's default view. A user can still pin another view, and then sees that one first.

### Turn off, delete or limit

Turn off a view you may need again. Deleting is permanent. You can't turn off the view that is the table's default.

By default, everyone can use all system views. You can assign security roles to a view, so that only people with those roles see it in the view selector. Three limits matter:

- The default public view can't be assigned to roles.
- Subgrids with a view selector still show the view.
- The view doesn't protect records. Table privileges decide which records appear in any view.

<details>
<summary><b>Self-check — Views</b></summary>

1. A "High-value deals" view should appear in the selector only for managers. What do you configure?
2. Would that stop other staff from reading those deals?
3. A public view is out of season but returns next year. Delete it?

Answers: (1) security roles on the view; (2) no, only table privileges do that; (3) no, turn it off.
</details>

---

## Configure access to the app

**A model-driven app is shared through security roles.** The role carries the privileges on the app's tables, so two people can open the same app and see different records.

1. Make sure the role covers the app's tables. A predefined role can be enough for standard tables. Custom tables need privileges added.
2. Share the app and choose its security roles.
3. Assign a role to each user, or to a team they belong to.
4. Send the link yourself. Sharing a model-driven app doesn't send an email.

You can't assign a role stronger than your own. The person must also exist as a user in the environment. A Microsoft 365 account alone isn't enough.

### Why can't they see it?

A user with only read access to the Model-driven App table, such as a Basic User, sees an app only if they hold a role assigned to it. System administrators, system customizers and environment makers can access every model-driven app. For environment makers that covers the app, not its data: the role alone has no access to the tables.

Use the **app access checker** to see why a particular user can or can't see an app. It checks licence and security, and both must be **Yes**.

In the classic app designer, validation reports warnings and errors. You can publish with warnings. You can't publish with errors, such as a missing site map.

<details>
<summary><b>Self-check — App access</b></summary>

1. You shared the app, and the user says nothing arrived. What went wrong?
2. An environment maker opens the app but can't see any orders. Why?
3. The access checker shows License: Yes and Security: No. What do you fix?

Answers: (1) nothing, because no email is sent; send the link; (2) the role gives no privileges on the tables; (3) give the user, or their team, a security role assigned to the app.
</details>

---

## Create generative pages by using natural language

**Describe the page you want, and AI builds it as a page in your model-driven app.** Generative pages work only in model-driven apps, and the result is React code.

Say what the page is for, which data it uses and how users interact with it. Link up to six Dataverse tables. You can attach an image, even a rough sketch, to show the layout.

An attached image guides the design. It isn't displayed on the page. To display a particular picture, store it in a Dataverse table, host it publicly, or add it as a web resource and give the agent the URL.

Refine the page by continuing the conversation, or edit the code on the **Code** tab. Test it before you publish, because generated code isn't guaranteed to be ready for production. Users can't open the page until you select **Save and Publish**.

Three more facts decide questions:

- **One maker at a time.** Collaboration isn't supported.
- **It can show the current record.** A page can accept a record ID when users open it. Add the page to a form, and the form passes the ID automatically.
- **It travels in a solution, but its history doesn't.** The target environment gets the last published code and the first prompt.

<details>
<summary><b>Self-check — Generative pages</b></summary>

1. You attached the company logo to the prompt, and the page doesn't show it. Why?
2. The page works in the designer, but users can't find it. What is left to do?
3. A colleague opens the page in the test environment and sees only one prompt. Is the import broken?

Answers: (1) an attached image only guides the design; (2) publish it; (3) no, only the first prompt and the last published code move.
</details>

---

## Charts and dashboards

**A chart summarises the records in a view, and a dashboard puts charts and lists on one page.**

### Configure charts

The chart shows whatever the current view contains. You preview it with one view, but it isn't tied to that view. A system chart can't be shared with only some users.

- Text columns can only be counted. Numeric columns can also be summed, averaged, or shown as a maximum or minimum.
- **Add a series** to plot a second column.
- Use a **Top** or **Bottom** rule to show only the highest or lowest results.
- You can stack items in bar, column and area charts only.
- An exported chart is configuration only. The target environment must already have the table, columns and views.

To put a chart on a form, add a subgrid and select **Show chart only**.

### Configure dashboards

| Dashboard | Who sees it | Purpose |
|---|---|---|
| User | The person who made it | Personal overview |
| System | All app users, once published | Shared overview |
| Interactive | Security roles you enable | Act on rows directly |

A user can choose their own dashboard as the default, which overrides the system one for that person.

A **standard dashboard** displays up to six components, which don't have to be related. An **interactive dashboard** is a workplace, where users act on a row without opening a list first. It comes in two forms. **Multi-stream** shows several streams, each of which can use a different table. **Single-stream** shows one stream from a view or a queue.

<details>
<summary><b>Self-check — Charts and dashboards</b></summary>

1. A manager wants the five customers with the highest revenue in one chart. What do you configure?
2. Support staff need to see cases, emails and tasks at once, and act on them. Which dashboard?
3. You import a chart, and it fails because a column is missing. Why wasn't the column included?

Answers: (1) a Top rule of five on the summed revenue; (2) a multi-stream interactive dashboard; (3) a chart export holds only the chart's configuration.
</details>

---

## Create a canvas app using data

**Start with data for speed, or start blank for control.** Choosing a table generates a working app. A blank app leaves the layout to you.

If a data source is missing from the **Data** pane, its connection may have expired or been revoked.

| Control | Job | Key property |
|---|---|---|
| Gallery | Browse many records | `Items` decides which records and in what order |
| Display form | Show one record | `Item` points to the record |
| Edit form | Create or change one record | `Item`, plus the form's mode |

To connect them, set the form's `Item` property to the gallery's selected record.

### Save with a form

`NewForm(Form1)` puts the form in New mode and fills it with default values. `SubmitForm(Form1)` checks required columns and other rules first. Then it creates a record in New mode, or updates the current record in Edit mode. `ResetForm(Form1)` discards unsaved changes.

After the save, the form's `OnSuccess` formula runs. If the save fails, `OnFailure` runs instead. So put "go to the thank-you screen" in `OnSuccess`, not after `SubmitForm`.

### Save with Patch

Use `Patch` when there is no form, when nobody needs to interact, or when a form spans several screens. The second argument decides what happens:

```
// Create
Patch(Orders, Defaults(Orders), {Title: "New"})

// Update
Patch(Orders, LookUp(Orders, ID = 7), {Title: "Changed"})
```

The base record must come from the same data source.

### Find records

`Filter` returns a table of every match. `LookUp` returns only the first match. `Search` finds text anywhere in a column.

To open a details screen with a value, pass it as the third argument: `Navigate(Screen2, ScreenTransition.None, {locId: 5})`. The value arrives as a context variable.

### Publish and share

Saving doesn't change what users see. Publishing does, and people with the app open must reload it. Sharing the app isn't enough either: users also need permission to its data sources.

A co-owner can use, edit and share the app, but can't delete it or change its owner. You can share with a security group, but not with a distribution group.

<details>
<summary><b>Self-check — Data in canvas apps</b></summary>

1. A button runs `SubmitForm(Form1)` and always updates the last record. You want a new one. What is missing?
2. `Patch(Orders, Defaults(Customers), {...})` doesn't create an order. Why?
3. A user opens a shared app, and every gallery is empty. What do you check?

Answers: (1) call `NewForm(Form1)` first, to put the form in New mode; (2) Defaults must use the same data source, Orders; (3) the user's permission to the data source.
</details>

---

## Design for performance

**Let the data source do the filtering.** That is **delegation**: Power Apps sends the query to the source, and only the matching rows come back.

```mermaid
flowchart TD
    A{"Can every part<br/>be delegated?"} -->|Yes| B["Source searches<br/>all rows"]
    A -->|No| C["App gets the<br/>first 500 rows"]
    C --> D["Results may be<br/>incomplete"]
```

One part that can't be delegated stops the whole query from being delegated. Power Apps marks such a formula with a blue underline or a yellow warning triangle.

You can raise the 500-row limit, currently to 10,000. That slows the app, and still misses rows in a larger table. To find problems early, set the limit to **1** while you test. A nondelegable query then returns a single record.

What can be delegated depends on the source. Dataverse supports more than Excel does. Collections never take part, so copying a table into one doesn't solve the problem.

### Fetch less

| Problem | Better choice |
|---|---|
| `LookUp` in every gallery row | A server-side view that joins the tables |
| `in` on a large table | `StartsWith`, which can use an index |
| Full images in a gallery | Dataverse thumbnails, with full images on a detail form |
| Data loaded into a collection first | A gallery connected directly, which loads in small steps |

Explicit column selection retrieves only the columns the app uses. It's on by default for new apps.

### Start faster

Heavy logic in `App.OnStart` slows loading. Spread it out:

- **First screen:** set `App.StartScreen`. Don't call `Navigate` in `App.OnStart`, which is retired.
- **Shared values:** use named formulas.
- **Logic for one screen:** use that screen's `OnVisible`.
- **Several independent data calls:** wrap them in `Concurrent`. The app waits for the longest call, not the total. The formulas must not depend on each other.

`App.StartScreen` can read named formulas but not variables or collections. Also, a screen can appear before `App.OnStart` finishes, so its variables may still be empty.

### Work offline

A canvas app can't run offline in a browser. Users need Power Apps Mobile. If the data is in Dataverse, use the built-in **offline-first** experience.

For other sources, `SaveData` and `LoadData` keep collections on the device. They don't resolve conflicts when the device reconnects. In a browser they store plain text, so keep sensitive data out.

<details>
<summary><b>Self-check — Performance</b></summary>

1. A search over 40,000 orders misses old records, with no error. What is the likely cause?
2. Four reference tables load one after another at start. How do you shorten the wait?
3. `App.StartScreen` returns an error when it reads a global variable. What do you use instead?

Answers: (1) the query isn't delegated, so only the first 500 rows are searched; (2) load them inside `Concurrent`; (3) a named formula.
</details>

---

## Design for accessibility and responsiveness

**Accessible means the app works by keyboard, by screen reader and without relying on colour.** Run the Accessibility checker in Power Apps Studio. It sorts issues into errors, warnings and tips. A missing accessible label on an interactive control is an error.

| Need | Setting |
|---|---|
| A screen reader names the control | `AccessibleLabel` with a description |
| A decorative picture is skipped | Empty `AccessibleLabel` |
| A control is reachable by keyboard | `TabIndex` of 0, never higher |
| A change is announced | A label with its `Live` property set |
| Text is readable | Contrast of at least 4.5:1 |
| Large text, icons and borders are visible | Contrast of at least 3:1 |

Screen readers follow position on the screen: top to bottom, then left to right. The order in the tree view doesn't matter. Name each screen clearly, because the name is read aloud.

These settings improve usability for everyone, because a logical order and clear labels help all users.

Never use colour alone. Add an icon or words to a red error. Pair a pen input control with a text input, so that people can type a signature.

### Make the layout responsive

First turn off **Scale to fit**, which is on by default. Then use **horizontal and vertical containers**. They place their controls for you, so you never set X and Y.

- **Fill portions** divides a container's space between its child containers.
- When a container's **Wrap** is on, its child controls ignore Align.
- If you position controls with formulas, don't drag them. Dragging replaces the formulas with fixed values.
- Inside a gallery, use `Parent.TemplateWidth` and `Parent.TemplateHeight`. `Parent.Width` is the whole gallery.

<details>
<summary><b>Self-check — Accessible and responsive design</b></summary>

1. A screen reader reads "image" for a background picture on every screen. What do you change?
2. The app looks like a stretched phone app on a monitor. What do you turn off first?
3. "Item added" appears at the bottom of the screen, and blind users miss it. What do you set?

Answers: (1) leave its AccessibleLabel empty; (2) Scale to fit; (3) the label's Live property.
</details>

---

## Automate business processes from canvas apps

**Any control in a canvas app can start a cloud flow.** Three steps are enough:

1. Create the flow with **Power Apps** as its trigger. You may see it listed as **Power Apps (V2)**.
2. Add the flow to the app.
3. Call it from a control's `OnSelect`: `SendWelcome.Run(txtEmail.Text, txtBody.Text)`.

The arguments are the flow's inputs, in order. Once started, the flow keeps running even if the user closes the app. Use a flow for work across services, such as sending an email and saving a file.

---

## Manage variables and collections

**First ask whether you need a variable at all.** Formulas recalculate when their inputs change, as they do in Excel. A variable doesn't: it keeps its value until a behaviour formula sets it again.

| Type | Set it with | Where you can use it |
|---|---|---|
| Global variable | `Set(varUser, "Ana")` | Every screen |
| Context variable | `UpdateContext({locOpen: true})` | One screen |
| Collection | `Collect` or `ClearCollect` | Every screen, as a table of rows |

You don't declare variables. Naming one in a function creates it, and its type comes from how you use it. Every `Set` for the same variable must use the same type. All of them start blank and lose their values when the app closes.

Some details worth knowing:

- `Navigate` is the only way to set a context variable from another screen.
- If a context variable and a global variable share a name, the context variable wins. Write `[@Name]` for the global one.
- `ClearCollect` empties the collection and then fills it. `Collect` adds to what is there.
- `Clear` works only on collections, not on a data source.
- Neither `Collect` nor `ClearCollect` can be delegated. From a large table, they load only the first part.
- For a value used inside a single formula, use `With`. It needs no variable.

To see every variable, its value and where it's used, select **Variables** in the app authoring menu.

<details>
<summary><b>Self-check — Variables and automation</b></summary>

1. A panel should open and close on one screen only. Which variable?
2. Each time users return to a screen, its collection has duplicate rows. The screen runs `Collect(colItems, Items)`. What do you change?
3. `Set(varTotal, Sum(colCart, Price))` ran at the start, and the total never changes. Why?
4. Can the user close the app while its flow is still sending emails?

Answers: (1) a context variable; (2) use `ClearCollect`; (3) a variable doesn't recalculate, so use a formula; (4) yes, the flow keeps running.
</details>

---

## Create reusable components and formulas

**Reuse values with named formulas, logic with user-defined functions, and controls with components.** Named formulas and user-defined functions are both written in `App.Formulas`.

### Named formulas

```
BrandColor = ColorValue("#1B4F72");
MyOrders = Filter(Orders, Owner = User().Email);
```

A named formula is always up to date, because it recalculates when its data changes. Nothing else in the app can change it. It's calculated only when needed, which can shorten loading. The limit is that it can't call behaviour functions such as `Set` or `Notify`.

### User-defined functions

A user-defined function adds parameters, so one definition covers many cases. Give a type to each parameter and to the result.

```
Discounted(Price: Number, Rate: Number): Number = Price * (1 - Rate);

AddToCart(Item: Text): Void = {
    Collect(colCart, {Name: Item});
    Notify("Added")
};
```

The second function changes data, so its body is in curly braces. It returns nothing, so its type is `Void`. A user-defined function can't call itself.

### Components

A **component** is a reusable group of controls. Change its definition, and every instance in the app changes. Custom properties connect it to the app.

| Property | Direction | Example |
|---|---|---|
| Input data | App to component | The title a header shows |
| Output data | Component to app | The item a menu has selected |
| Action | The app runs logic in the component | Reset the component |
| Event | The component runs logic from the app | A button inside it was selected |

A component inside an app can't see the app's variables unless you turn on **Access app scope**. In a component library that setting isn't available.

### Component libraries

Use a **component library** to reuse components across apps.

1. Save **and publish** the library. Apps can't get a version that is only saved.
2. Makers of the consuming apps are notified, then review and accept the update. Their apps don't change by themselves.

If a maker creates a local copy of a library component, that copy stops receiving updates. To prevent local edits, turn off the component's customization setting. You can't delete a library while a canvas app references it.

Libraries hold canvas components, not code components. In a model-driven app, you can use the components on custom pages.

<details>
<summary><b>Self-check — Reuse</b></summary>

1. Ten screens calculate tax from a price and a country code. Named formula or user-defined function?
2. You fixed a header in the library and saved it, but no app shows an update. Why?
3. The app must react when a button inside a component is selected. Which property type?

Answers: (1) a user-defined function, because it needs parameters; (2) the library wasn't published; (3) an event property.
</details>

---

## Implement error handling

**Handle an error where it happens if you can. Use the app-wide handler for the rest.**

```mermaid
flowchart TD
    A{"IfError<br/>handles it?"} -->|Yes| B["Use the<br/>new value"]
    A -->|No| C{"App.OnError<br/>is set?"}
    C -->|Yes| D["Your<br/>report"]
    C -->|No| E["Default<br/>banner"]
```

`IfError(1/x, 0)` replaces the error with a value, so the calculation can continue. `App.OnError` can't do that. By the time it runs, the error has happened, and it only controls how the error is reported. To keep the default banner for some errors, rethrow them with `Error(FirstError)`.

To treat one kind of error differently, check `FirstError.Kind`.

### Errors in a sequence of actions

A chained formula doesn't stop at an error. In `Patch(Orders, ...); Patch(Log, ...)`, the second Patch runs even if the first fails. Wrap the first in `IfError` when the next step depends on it. `ForAll` behaves the same way: one failed row doesn't stop the others.

### Before and after a save

| Function | When | Purpose |
|---|---|---|
| `Validate` | Before | Checks values against the data source's rules |
| `Errors` | After | Returns what went wrong with earlier changes |
| `Notify` | Any time | Shows a banner to the user, up to 500 characters |

`ErrorKind.Conflict` means that someone else changed the same record. Refresh the data and try again.

<details>
<summary><b>Self-check — Error handling</b></summary>

1. The app writes a log entry even when the order wasn't saved. What do you change?
2. A label must show 0 instead of a division error. IfError or App.OnError?
3. A save fails with ErrorKind.Conflict. What should the app do?

Answers: (1) wrap the order's Patch in IfError, so the log runs only on success; (2) IfError, because App.OnError can't replace a value; (3) refresh the data and try the change again.
</details>

---

## Test canvas apps

**Use Live monitor to find out why an app behaves as it does. Use Test Studio to check again and again that it still works.**

**Live monitor** lists events as they happen, in Power Apps Studio or in the published app. For each one, you see the formula, the request, the response and the duration. That makes it the tool for slow or failing data calls.

- To see source expressions for a published app, turn on **Debug published app**. Turn it off afterwards, because it affects performance.
- To monitor a phone, copy the monitor link and open it in Power Apps mobile, not in a browser.
- Add `Trace("Total: " & varTotal)` to write your own entries. It works only in behaviour formulas, such as `OnSelect`.

**Test Studio** records your steps or lets you write them, then plays them back. `Assert(CountRows(colCart) = 1, "Cart is wrong")` fails the test case if the condition is false.

- You must be the app's creator or a co-owner, and the app must be saved.
- Publish before you record or play back. Otherwise the last published version runs.
- The app doesn't restart between the test cases of a suite. A case starts on the screen where the last one ended.
- Keep some manual testing. Microsoft doesn't recommend relying completely on automation.

<details>
<summary><b>Self-check — Testing</b></summary>

1. A published app is slow for one user. Which tool shows how long each data call takes?
2. You fixed a test and played it back, but the old steps ran. Why?
3. The second test case fails because it starts on the wrong screen. How do you fix it?

Answers: (1) Live monitor; (2) you didn't publish the change; (3) navigate to the start screen as its first step.
</details>

---

## Create a Copilot Studio agent from a canvas app

**Agent builder turns the knowledge, logic and actions of a canvas app into an agent.** It works only with canvas apps. You start in Power Apps, then edit, test and publish the agent in Copilot Studio.

1. A tenant administrator turns on **Publish Copilots with AI features** in the Power Platform admin center.
2. Select the app and choose **Create agent from app**.
3. Describe the agent's goal. Agent builder uses it, with the app's metadata, to write instructions and extract triggers and knowledge.
4. Review the instructions and create the agent.

If you change the goal, regenerate the instructions so that they match. Keep each instruction short and specific, because a sentence with too many conditions may not work as intended. Add a new instruction where it belongs in the sequence, not at the end.

If the app's actions are missing, check its connections. Agent builder can't extract actions when it can't find a data source connection.

<details>
<summary><b>Self-check — Agent from an app</b></summary>

1. A maker wants to create an agent from a model-driven app with agent builder. Is that possible?
2. The new agent has knowledge but no actions. What do you check?
3. Where do you publish the agent?

Answers: (1) no, it works only with canvas apps; (2) the app's data source connections; (3) in Copilot Studio.
</details>

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab AB-410 Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-ab-410-microsoft-intelligent-applications-builder-tests/?referralCode=EACF96A8D8821095BD8E)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps worth carrying into the exam

- **"Embed a canvas app to add a full page."** That needs a custom page.
- **"Reuse the existing canvas app as a custom page."** It isn't supported.
- **"Users can edit the quick view form."** It's read-only. Use a form component control.
- **"Give each team its own quick create form."** Everyone gets the same one.
- **"Move the form up in the order to restrict it."** Security roles restrict it.
- **"Limit the view to a role to protect the data."** Table privileges protect data.
- **"Sharing the app emails a link."** That isn't so for a model-driven app.
- **"Attach the picture that the page should display."** An attached image guides the design only.
- **"Load the table into a collection to avoid delegation limits."** The collection gets only the first part.
- **"Set the first screen with Navigate in App.OnStart."** Use App.StartScreen.
- **"Set TabIndex to 1, 2 and 3."** Use 0 and a logical layout.
- **"The variable updates when the data changes."** A named formula does. A variable doesn't.
- **"Save the library to update the apps."** Publish it, and then each maker accepts the update.
- **"App.OnError can return a default value."** IfError does that.
- **"The second Patch won't run if the first fails."** It will, unless you use IfError.
- **"Test Studio shows slow requests."** Live monitor does.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 AB-410 Practice Tests on Udemy](https://www.udemy.com/course/dcl-ab-410-microsoft-intelligent-applications-builder-tests/?referralCode=EACF96A8D8821095BD8E) · [← AB-410 exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
