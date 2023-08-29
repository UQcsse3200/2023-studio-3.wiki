## Introduction
The game uses a currency system to enable the user to buy turrets and get upgrades. The Currency makes use of ServiceLocator to enable global access to the currency, this is done with the CurrencyService. CurrencyService is a service where you can get access to any currency that is implemented (as of Sprint 1 'Scrap').

![UML-economy](https://github.com/UQcsse3200/2023-studio-3/assets/104761532/c2ee434c-9ff0-47d6-be55-7ce90efab1b8)
This is the UML for the economy class. (Some components were not expanded and can be found in other areas of the wiki.

## Usage
The main usage of currency would be buying an item, you can do this with the following:
```java
public class Inventory {

    ArrayList<Item> inv = new ArrayList<>();

    public Inventory() {}

    public void buyItem(Item item) {
        // Get the scrap from the Service Locator
        Scrap scrap = ServiceLocator.getCurrencyService().getScrap();
        // Check if you can buy price
        if (scrap.canBuy(item.price())) {
            // Decreases scrap count by price
            scrap.modify(-item.price());
        } else {
            // Handle case cannot buy item
        }
    }
}
```
where in the above you check if you can buy your item with `scrap.canBuy()` and modify the currency with `scrap.modify()`.

# Currency Display
A label, currently placed on the left side of the screen, which shows the amount of currency owned. Can be updated using:
```java
ServiceLocator.getCurrencyService().getCurrencyDisplay().updateScrapsStats()
```

## Design

The design of the currency, formally known as scrap, was sourced from a resource pack (https://beast-pixels.itch.io/crafting-materials).

![scrap](https://github.com/UQcsse3200/2023-studio-3/assets/105903852/34d47074-d709-49a5-9692-0c7c3397ef56)

The design of the currency amount display on the screen was created using a combination of the scrap image and a banner sourced from a resource pack (https://mounirtohami.itch.io/pixel-art-gui-elements)

![scrapsUI](https://github.com/UQcsse3200/2023-studio-3/assets/105903852/dc034cd8-6926-4643-80e0-6b2b51185943)

The design of the mining tower was done using a 35 pixel x 35 pixel guideline for the design of towers

![mine_tower](https://github.com/UQcsse3200/2023-studio-3/assets/105903852/a746cb68-f1a5-45e2-89db-41490fb49edc)
