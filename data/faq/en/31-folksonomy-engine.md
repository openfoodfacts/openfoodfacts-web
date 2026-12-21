---
id: folksonomy
title: Folksonomy Engine
icon: 📖
icon_name: book
order: 31
lang: en
---

## What is the Folksonomy Engine ?

The Folksonomy Engine is a system that allows users to add custom tags, or properties, to food products in Open Food Facts, the world's largest open-food database. This lets people categorize and describe food in new ways, beyond the existing predefined properties.

---

## Can I add folksonomy properties in other languages, than English?

The property name should be in English only, but the value itself can be in every language you want. To specify, which language the content is written in, you can use [:[xx-lang-code]](https://wiki.openfoodfacts.org/Language_code_folksonomy_modifier) modifier (relevant [forum](https://forum.openfoodfacts.org/t/language-code-folksonomy-modifier/2238/) discussion). 

It is not recommended to mix many languages together in one value. Instead, prefer this modifier. For instance, if you want to add "storage_conditions" property and your product has these instructions in two languages:

- Store in a cool and dry place. (English)
- Хранить в прохладном и сухом месте. (Russian)

then add "storage_conditions:en" and "storage_conditions:ru" separately. You can also add the date modifier in format "_:yyyy-mm-dd_"  to show when you saw this information on packaging.


*Sources:* Wiki: https://wiki.openfoodfacts.org/Language_code_folksonomy_modifier
Forum topic: https://forum.openfoodfacts.org/t/language-code-folksonomy-modifier/2238

---
