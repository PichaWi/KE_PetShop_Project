# Pet Shop Ontology – Full Description

This document describes every part of `KEproject_Petshop.ofn`: classes, individuals, properties, SWRL rules, sample data and the competency-question queries with their expected results.

Namespace: `http://www.example.org/petshop#` (prefix `:`)

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Design decisions](#2-design-decisions)
3. [Classes](#3-classes)
4. [Value individuals](#4-value-individuals)
5. [Object properties](#5-object-properties)
6. [Data properties](#6-data-properties)
7. [SWRL rules](#7-swrl-rules)
8. [Sample data](#8-sample-data)
9. [Competency questions and queries](#9-competency-questions-and-queries)
10. [Knowledge sources](#10-knowledge-sources)

---

## 1. Purpose and scope

The ontology models the products sold in a pet shop and the pets they are meant for. A system built on it can match a product to a pet by species, life stage, size, breed, lifestyle, health condition and ingredients. Customers and staff can then find suitable, safe products quickly.

**Supported applications**

- Product recommendation for a pet shop website or in-store kiosk
- Allergy filter that excludes foods containing an ingredient a pet reacts to
- Feeding guide that calculates a pet's daily calorie need and portion size
- Staff support tool for answering customer questions consistently

**Scope:** dog and cat products only (pet food, accessories, grooming and health-care products), with the pet characteristics, health conditions, ingredients, brands and staff needed to describe them.

**Out of scope:** other animals, veterinary diagnosis and treatment, live-animal sales, grooming and boarding services, and inventory logistics.

---

## 2. Design decisions

**Categories are classes; specific values are individuals.** A health condition such as hairball is one specific thing, so `hairball` is an individual of the class `DigestiveCondition`. The same applies to pet characteristics: `indoor` is an individual of `LivingEnvironment`, `senior` is an individual of `LifeStage`. SWRL rules can only refer to named individuals in their heads (for example `-> hasRiskOf(?p, hairball)`), so this design is required for the rules to work.

**Breed carries domain knowledge.** Each breed individual states its coat type, its size (for dog breeds) and the conditions it is predisposed to. A user only enters a pet's breed, and the reasoner derives the rest.

**Inferred-only properties.** Six object properties and two data properties are never asserted by hand. They are filled only by SWRL rules: `hasRiskOf`, `forPetName`, `matchesLifeStageOf`, `matchesLifestyleOf`, `recommendedForPet`, `isUnsafeFor`, `hasRER` and `hasDailyCalorieNeed`.

**Two species properties.** `isSuitableFor` is entered by hand and points to a species reference (`cat_generic`, `dog_generic`): "this product is for cats". `forPetName` is inferred by rules 15–16 and points to a specific pet: "this product suits Mali". CatProduct and DogProduct are defined with `isSuitableFor`, so they still classify products correctly when no sample pets exist. A product for both species is classified into both classes.

**Simple vs. complex questions.** A simple competency question is answered from asserted facts with SPARQL alone. A complex question needs SWRL rules to infer new facts first; with the reasoner off, its query returns nothing.

---

## 3. Classes

### 3.1 Top level

All seven top-level classes are mutually disjoint.

| Class | Description |
|---|---|
| Product | Any item sold in the pet shop |
| Pet | An animal a product is designed for |
| Pet_characteristics | Attributes of a pet used to match products: life stage, size, coat, breed and lifestyle |
| HealthCondition | A health need that affects which products suit a pet |
| Ingredient | A component of a pet food product |
| Brand | The manufacturer or brand of a product |
| Person | A member of the pet shop staff |

### 3.2 Product

| Class | Superclass | Description |
|---|---|---|
| PetFood | Product | Food eaten by a dog or cat |
| DryFood | PetFood | Dry kibble with low moisture, sold in bags |
| WetFood | PetFood | Canned or pouch food with high moisture |
| Treat | PetFood | Snacks for rewards, training or dental care; not a complete meal |
| PrescriptionDiet | PetFood | Food formulated for a specific health condition, such as kidney care |
| Accessory | Product | Non-food items for daily care |
| Toy | Accessory | Balls, chew toys, rope toys, cat wands |
| Bed | Accessory | Beds, cushions and mats |
| Bowl | Accessory | Food and water bowls and feeders |
| CollarAndLeash | Accessory | Collars, harnesses and leashes |
| GroomingProduct | Product | Products that clean and maintain coat, skin and nails |
| Shampoo | GroomingProduct | Pet shampoos and conditioners |
| Brush | GroomingProduct | Brushes, combs and de-shedding tools |
| HealthCareProduct | Product | Non-prescription products that support health |
| Supplement | HealthCareProduct | Vitamins, joint supplements and probiotics |
| FleaAndTickControl | HealthCareProduct | Spot-on treatments, sprays and collars against parasites |

### 3.3 Pet

| Class | Superclass | Description |
|---|---|---|
| Cat | Pet | Domestic cat. Disjoint with Dog |
| Dog | Pet | Domestic dog. Disjoint with Cat |

### 3.4 Pet_characteristics

`LifeStage`, `PetSize`, `CoatType`, `Breed` and `Lifestyle` are mutually disjoint. The three `Lifestyle` subclasses are also mutually disjoint.

| Class | Superclass | Description |
|---|---|---|
| LifeStage | Pet_characteristics | Age stage that sets nutritional needs |
| PetSize | Pet_characteristics | Body size group, mainly for dogs |
| CoatType | Pet_characteristics | Hair length; long hair raises hairball risk in cats |
| Breed | Pet_characteristics | Breed of the pet, carrying coat, size and predisposition knowledge |
| CatBreed | Breed | Cat breeds. Disjoint with DogBreed |
| DogBreed | Breed | Dog breeds. Disjoint with CatBreed |
| Lifestyle | Pet_characteristics | How the pet lives day to day |
| LivingEnvironment | Lifestyle | Indoor or outdoor |
| ActivityLevel | Lifestyle | How active the pet is |

### 3.5 HealthCondition

All seven subclasses are mutually disjoint. The conditions themselves are individuals (Section 4.2).

| Class | Description |
|---|---|
| FoodAllergy | Allergic reaction to a specific ingredient |
| DigestiveCondition | Conditions of the digestive tract |
| WeightCondition | Body weight problems |
| SkinAndCoatCondition | Skin and coat problems |
| UrinaryCondition | Kidney and urinary tract problems |
| JointCondition | Joint and bone problems |
| DentalCondition | Teeth and gum problems |

### 3.6 Ingredient

| Class | Description |
|---|---|
| ProteinSource | Main protein such as chicken, beef, salmon, lamb |
| Grain | Cereals such as wheat, rice, corn |
| VegetableAndFruit | Plant ingredients such as pumpkin, carrot |
| Additive | Vitamins, minerals and supplements such as taurine |

### 3.7 Person

| Class | Description |
|---|---|
| Staff | A person who works in the pet shop |
| StoreManager | Staff member who manages the shop, product range and staff |
| Cashier | Staff member who handles payment and sales at the counter |
| Customer | A person who buys products for their pets |

### 3.8 Defined classes

These have necessary and sufficient conditions, so the reasoner classifies products into them automatically.

| Class | Definition | Inferred members (sample data) |
|---|---|---|
| CatProduct | `Product and (isSuitableFor some Cat)` | All products suitable for cats |
| DogProduct | `Product and (isSuitableFor some Dog)` | All products suitable for dogs |
| GrainFreeFood | `PetFood and (isGrainFree value true)` | AdultDogLambGrainFree, KidneyCareCatWet, LightDogChickenWet |
| SeniorFood | `PetFood and (targetsLifeStage value senior)` | IndoorCatChickenLight, KidneyCareCatWet, SeniorCatSalmonDry, SeniorSmallDogChicken |
| WeightControlFood | `PetFood and (isRecommendedFor some WeightCondition)` | IndoorCatChickenLight, LightDogChickenWet |

---

## 4. Value individuals

### 4.1 Pet characteristics

Each group is declared `DifferentIndividuals`, so two values in the same group can never be the same.

| Class | Individuals |
|---|---|
| LifeStage | juvenile, adult, senior |
| PetSize | small, medium, large |
| CoatType | shortHair, longHair |
| LivingEnvironment | indoor, outdoor, mixedEnvironment |
| ActivityLevel | lowActivity, moderateActivity, highActivity |

### 4.2 Health conditions

| Class | Individual | Triggered by (allergies only) |
|---|---|---|
| FoodAllergy | chickenAllergy | chicken |
| FoodAllergy | beefAllergy | beef |
| FoodAllergy | fishAllergy | salmon |
| FoodAllergy | wheatAllergy | wheat |
| DigestiveCondition | sensitiveStomach, hairball | |
| WeightCondition | obesity, underweight | |
| SkinAndCoatCondition | skinAllergy, drySkin | |
| UrinaryCondition | kidneyDisease, urinaryStones | |
| JointCondition | arthritis, hipDysplasia | |
| DentalCondition | dentalPlaque | |

### 4.3 Ingredients

| Class | Individuals |
|---|---|
| ProteinSource | chicken, beef, salmon, lamb |
| Grain | wheat, rice, corn |
| VegetableAndFruit | pumpkin, carrot |
| Additive | taurine |

### 4.4 Breeds

| Breed | Class | breedCoatType | hasPetSize | isPredisposedTo |
|---|---|---|---|---|
| persian | CatBreed | longHair | | kidneyDisease, hairball |
| maineCoon | CatBreed | longHair | | hipDysplasia |
| siamese | CatBreed | shortHair | | |
| britishShorthair | CatBreed | shortHair | | obesity |
| labrador | DogBreed | shortHair | large | obesity, hipDysplasia |
| goldenRetriever | DogBreed | longHair | large | hipDysplasia, skinAllergy |
| shihTzu | DogBreed | longHair | small | dentalPlaque |
| pomeranian | DogBreed | longHair | small | dentalPlaque |
| beagle | DogBreed | shortHair | medium | obesity |

### 4.5 Brands and species references

| Individual | Class | Purpose |
|---|---|---|
| BrandA, BrandB | Brand | Sample brands |
| cat_generic | Cat | Species reference used by `isSuitableFor` on products |
| dog_generic | Dog | Species reference used by `isSuitableFor` on products |

### 4.6 Person names

| Class | Individual |
|---|---|
| Customer | Nida, Somchai |

---

## 5. Object properties

### 5.1 Product properties

| Property | Domain | Range | Characteristics | Description |
|---|---|---|---|---|
| isSuitableFor | Product | Pet | | Species the product is designed for (`cat_generic`, `dog_generic`) |
| hasBrand | Product | Brand | Functional | Brand that makes the product |
| goesWellWith | Product | Product | Symmetric | Products sold or used together |
| isRecommendedFor | Product | HealthCondition | | Condition the product helps manage |
| hasIngredient | PetFood | Ingredient | | Ingredient in a food |
| hasMainProtein | PetFood | ProteinSource | Sub-property of hasIngredient | Main protein of a food |
| targetsCharacteristic | Product | Pet_characteristics | Super-property | Characteristic a product is designed for |
| targetsLifeStage | Product | LifeStage | Sub-property of targetsCharacteristic | Life stage a product is made for |
| isSuitableForSize | Product | PetSize | Sub-property of targetsCharacteristic | Pet size a product fits |
| targetsLifeStyle | Product | Lifestyle | Sub-property of targetsCharacteristic | Lifestyle a product is made for, such as indoor or low activity |

### 5.2 Pet properties

| Property | Domain | Range | Characteristics | Description |
|---|---|---|---|---|
| hasCharacteristic | Pet | Pet_characteristics | Super-property | A characteristic of a pet |
| hasLifeStage | Pet | LifeStage | Functional, sub-property of hasCharacteristic | Current life stage (inferred from age) |
| hasSize | Pet | PetSize | Functional, sub-property of hasCharacteristic | Size group (inferred from breed for dogs) |
| hasCoatType | Pet | CoatType | Functional, sub-property of hasCharacteristic | Coat length (inferred from breed) |
| hasBreed | Pet | Breed | Functional, sub-property of hasCharacteristic | Breed of the pet |
| hasLivingEnvironment | Pet | LivingEnvironment | Functional, sub-property of hasCharacteristic | Indoor or outdoor |
| hasActivityLevel | Pet | ActivityLevel | Functional, sub-property of hasCharacteristic | Activity level |
| hasCondition | Pet | HealthCondition | | A diagnosed condition, including food allergies |
| owns | Customer | Pet | Inverse of isOwnedBy | A pet owned by the customer |
| isOwnedBy | Pet | Customer | Inverse of owns | The customer who owns the pet |

### 5.3 Knowledge properties

| Property | Domain | Range | Description |
|---|---|---|---|
| breedCoatType | Breed | CoatType | Typical coat of the breed |
| hasPetSize | Breed | PetSize | Functional | Typical size of the breed |
| isPredisposedTo | Breed | HealthCondition | Conditions the breed is prone to |
| triggeredBy | FoodAllergy | Ingredient | Ingredient that causes the allergy |

### 5.4 Inferred-only properties

These are filled by SWRL rules and must never be asserted by hand.

| Property | Domain | Range | Filled by | Meaning |
|---|---|---|---|---|
| hasRiskOf | Pet | HealthCondition | 12, 13, 14 | Pet is at risk of the condition |
| forPetName | Product | Pet | 15, 16 | The specific pet (for example Mali or Buddy) a product suits, inferred from `isSuitableFor` and the pet's species |
| matchesLifeStageOf | PetFood | Pet | 17 | Food targets the pet's current life stage |
| matchesLifestyleOf | Product | Pet | 18, 19 | Product targets the pet's living environment or activity level |
| recommendedForPet | Product | Pet | 20, 21 | Product addresses a condition or risk of the pet |
| isUnsafeFor | PetFood | Pet | 22 | Food contains an ingredient the pet is allergic to |

---

## 6. Data properties

| Property | Domain | Range | Characteristics | Description |
|---|---|---|---|---|
| hasName | Person or Pet or Product | xsd:string | | Display name |
| hasAge | Person or Pet | xsd:integer | Functional | Age in years |
| hasPrice | Product | xsd:decimal | Functional | Price in Thai Baht |
| hasWeight | Product | xsd:decimal | | Net package weight in kg |
| hasCaloriePerKg | PetFood | xsd:decimal | | Energy density in kcal per kg |
| hasExpiryDate | PetFood | xsd:date | | Expiry date of the lot |
| isGrainFree | PetFood | xsd:boolean | | True if the food contains no grain |
| hasBodyWeight | Pet | xsd:decimal | Functional | Pet's body weight in kg |
| hasRER | Pet | xsd:decimal | Inferred only | Resting energy requirement in kcal per day |
| hasDailyCalorieNeed | Pet | xsd:decimal | Inferred only | Daily energy requirement in kcal per day |
| hasNeuterStatus | Pet | xsd:boolean | | True if the pet is neutered; used by the obesity and calorie rules |

---

## 7. SWRL rules

The ontology contains 27 rules. Each rule has a name (`rdfs:label`) and an explanation (`rdfs:comment`), both visible in SWRLTab. The number at the start of each name keeps the rules in order. Run them with **Pellet**; HermiT does not support the `swrlb:` built-ins.

**Warning:** when a class, property or individual is deleted in Protégé, every rule that uses it is deleted too, without notice. Check the rule count in SWRLTab after any deletion.

| Rule | What it does |
|---|---|
| 01_CoatTypeFromBreed | A pet inherits the coat type of its breed. |
| 02_SizeFromBreed | A pet inherits the size of its breed. |
| 03_JuvenileByAge | Any pet under 1 year old is juvenile. |
| 04_CatAdultByAge | A cat aged 1 to 6 is adult. |
| 05_CatSeniorByAge | A cat aged 7 or more is senior. |
| 06_SmallDogAdultByAge | A small dog aged 1 to 7 is adult. |
| 07_SmallDogSeniorByAge | A small dog aged 8 or more is senior. |
| 08_MediumDogAdultByAge | A medium dog aged 1 to 6 is adult. |
| 09_MediumDogSeniorByAge | A medium dog aged 7 or more is senior. |
| 10_LargeDogAdultByAge | A large dog aged 1 to 5 is adult. |
| 11_LargeDogSeniorByAge | A large dog aged 6 or more is senior. |
| 12_RiskFromBreed | A pet inherits the health risks its breed is predisposed to. |
| 13_ObesityRiskFromLifestyle | An indoor, neutered, low-activity pet is at risk of obesity. |
| 14_HairballRiskLongHairIndoorCat | A long-haired indoor cat is at risk of hairballs. |
| 15_ProductSuitableForCat | A cat product is suitable for every cat. |
| 16_ProductSuitableForDog | A dog product is suitable for every dog. |
| 17_FoodMatchesLifeStage | A suitable food that targets the pet's current life stage matches it. |
| 18_ProductMatchesEnvironment | A suitable product that targets the pet's living environment matches its lifestyle. |
| 19_ProductMatchesActivityLevel | A suitable product that targets the pet's activity level matches its lifestyle. |
| 20_RecommendForCondition | A suitable product that treats a condition the pet has is recommended. |
| 21_RecommendForRisk | A suitable product that addresses a risk the pet has is recommended. |
| 22_UnsafeFoodForAllergy | A food containing an ingredient that triggers the pet's allergy is unsafe. |
| 23_CalculateRER | Resting energy requirement: RER = 30 x body weight (kg) + 70. |
| 24_DailyCalorieNeuteredDog | Daily calorie need of a neutered dog = RER x 1.6. |
| 25_DailyCalorieIntactDog | Daily calorie need of an intact dog = RER x 1.8. |
| 26_DailyCalorieNeuteredCat | Daily calorie need of a neutered cat = RER x 1.2. |
| 27_DailyCalorieIntactCat | Daily calorie need of an intact cat = RER x 1.4. |

### Breed to coat type and size (rules 01–02)

The pet inherits coat type and size from its breed, so the user only enters the breed.

```
# 01_CoatTypeFromBreed
hasBreed(?p, ?b) ^ breedCoatType(?b, ?c) -> hasCoatType(?p, ?c)
# 02_SizeFromBreed
hasBreed(?p, ?b) ^ hasPetSize(?b, ?s) -> hasSize(?p, ?s)
```

### Life stage from age, species and size (rules 03–11)

Larger dogs age faster, so they become senior earlier. Cut-off ages are approximate. A dog's life stage depends on its size, which comes from its breed (rule 02), so these rules show chained inference.

```
# 03_JuvenileByAge
Pet(?p) ^ hasAge(?p, ?a) ^ swrlb:lessThan(?a, 1) -> hasLifeStage(?p, juvenile)
# 04_CatAdultByAge
Cat(?p) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 1) ^ swrlb:lessThan(?a, 7) -> hasLifeStage(?p, adult)
# 05_CatSeniorByAge
Cat(?p) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 7) -> hasLifeStage(?p, senior)
# 06_SmallDogAdultByAge
Dog(?p) ^ hasSize(?p, small) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 1) ^ swrlb:lessThan(?a, 8) -> hasLifeStage(?p, adult)
# 07_SmallDogSeniorByAge
Dog(?p) ^ hasSize(?p, small) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 8) -> hasLifeStage(?p, senior)
# 08_MediumDogAdultByAge
Dog(?p) ^ hasSize(?p, medium) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 1) ^ swrlb:lessThan(?a, 7) -> hasLifeStage(?p, adult)
# 09_MediumDogSeniorByAge
Dog(?p) ^ hasSize(?p, medium) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 7) -> hasLifeStage(?p, senior)
# 10_LargeDogAdultByAge
Dog(?p) ^ hasSize(?p, large) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 1) ^ swrlb:lessThan(?a, 6) -> hasLifeStage(?p, adult)
# 11_LargeDogSeniorByAge
Dog(?p) ^ hasSize(?p, large) ^ hasAge(?p, ?a) ^ swrlb:greaterThanOrEqual(?a, 6) -> hasLifeStage(?p, senior)
```

### Health risks (rules 12–14)

Risk comes from the breed, from lifestyle (indoor, neutered, low activity), or from coat type plus environment.

```
# 12_RiskFromBreed
hasBreed(?p, ?b) ^ isPredisposedTo(?b, ?c) -> hasRiskOf(?p, ?c)
# 13_ObesityRiskFromLifestyle
Pet(?p) ^ hasLivingEnvironment(?p, indoor) ^ hasNeuterStatus(?p, true) ^ hasActivityLevel(?p, lowActivity) -> hasRiskOf(?p, obesity)
# 14_HairballRiskLongHairIndoorCat
Cat(?p) ^ hasCoatType(?p, longHair) ^ hasLivingEnvironment(?p, indoor) -> hasRiskOf(?p, hairball)
```

### Species match (rules 15–16)

Links each product to every individual pet of the right species.

```
# 15_ProductSuitableForCat
Cat(?p) ^ isSuitableFor(?x, ?s) ^ Cat(?s) -> forPetName(?x, ?p)
# 16_ProductSuitableForDog
Dog(?p) ^ isSuitableFor(?x, ?s) ^ Dog(?s) -> forPetName(?x, ?p)
```

### Life stage and lifestyle match (rules 17–19)

```
# 17_FoodMatchesLifeStage
PetFood(?f) ^ forPetName(?f, ?p) ^ hasLifeStage(?p, ?l) ^ targetsLifeStage(?f, ?l) -> matchesLifeStageOf(?f, ?p)
# 18_ProductMatchesEnvironment
forPetName(?x, ?p) ^ hasLivingEnvironment(?p, ?e) ^ targetsLifeStyle(?x, ?e) -> matchesLifestyleOf(?x, ?p)
# 19_ProductMatchesActivityLevel
forPetName(?x, ?p) ^ hasActivityLevel(?p, ?v) ^ targetsLifeStyle(?x, ?v) -> matchesLifestyleOf(?x, ?p)
```

### Recommendation (rules 20–21)

A product is recommended when it suits the species and addresses a condition the pet has or is at risk of.

```
# 20_RecommendForCondition
forPetName(?x, ?p) ^ hasCondition(?p, ?c) ^ isRecommendedFor(?x, ?c) -> recommendedForPet(?x, ?p)
# 21_RecommendForRisk
forPetName(?x, ?p) ^ hasRiskOf(?p, ?c) ^ isRecommendedFor(?x, ?c) -> recommendedForPet(?x, ?p)
```

### Allergy safety (rule 22)

`hasMainProtein` is a sub-property of `hasIngredient`, so the main protein is also checked. SWRL cannot express negation, so the rule infers what is *unsafe* and the query removes it with `FILTER NOT EXISTS`.

```
# 22_UnsafeFoodForAllergy
forPetName(?f, ?p) ^ hasCondition(?p, ?a) ^ FoodAllergy(?a) ^ triggeredBy(?a, ?i) ^ hasIngredient(?f, ?i) -> isUnsafeFor(?f, ?p)
```

### Daily calorie need (rules 23–27)

RER = 30 × body weight (kg) + 70, valid for about 2 to 45 kg; used because Pellet does not support `swrlb:pow`. The daily need is RER times an approximate factor for healthy adult pets.

```
# 23_CalculateRER
Pet(?p) ^ hasBodyWeight(?p, ?w) ^ swrlb:multiply(?x, ?w, 30) ^ swrlb:add(?r, ?x, 70) -> hasRER(?p, ?r)
# 24_DailyCalorieNeuteredDog
Dog(?p) ^ hasNeuterStatus(?p, true) ^ hasRER(?p, ?r) ^ swrlb:multiply(?m, ?r, 1.6) -> hasDailyCalorieNeed(?p, ?m)
# 25_DailyCalorieIntactDog
Dog(?p) ^ hasNeuterStatus(?p, false) ^ hasRER(?p, ?r) ^ swrlb:multiply(?m, ?r, 1.8) -> hasDailyCalorieNeed(?p, ?m)
# 26_DailyCalorieNeuteredCat
Cat(?p) ^ hasNeuterStatus(?p, true) ^ hasRER(?p, ?r) ^ swrlb:multiply(?m, ?r, 1.2) -> hasDailyCalorieNeed(?p, ?m)
# 27_DailyCalorieIntactCat
Cat(?p) ^ hasNeuterStatus(?p, false) ^ hasRER(?p, ?r) ^ swrlb:multiply(?m, ?r, 1.4) -> hasDailyCalorieNeed(?p, ?m)
```

---

## 8. Sample data

### 8.1 Products

| Individual | Class | For | Life stage | Main protein | Other ingredients | Recommended for | Targets lifestyle | Price (THB) | kcal/kg | Grain-free | Brand |
|---|---|---|---|---|---|---|---|---|---|---|---|
| SeniorCatSalmonDry | DryFood | Cat | senior | salmon | rice | hairball | | 650 | 3700 | No | BrandA |
| IndoorCatChickenLight | DryFood | Cat | adult, senior | chicken | rice, pumpkin | obesity, hairball | indoor | 720 | 3300 | No | BrandB |
| KidneyCareCatWet | PrescriptionDiet | Cat | senior | chicken | | kidneyDisease | | 65 | 1100 | Yes | BrandA |
| KittenSalmonDry | DryFood | Cat | juvenile | salmon | rice, taurine | | | 420 | 4000 | No | BrandB |
| AdultDogLambGrainFree | DryFood | Dog | adult | lamb | pumpkin | chickenAllergy, skinAllergy | | 890 | 3500 | Yes | BrandB |
| LightDogChickenWet | WetFood | Dog | adult | chicken | carrot | obesity | lowActivity | 75 | 900 | Yes | BrandA |
| LargeDogBeefDry | DryFood | Dog | adult | beef | corn | hipDysplasia | | 1590 | 3600 | No | BrandB |
| SeniorSmallDogChicken | DryFood | Dog | senior | chicken | rice | dentalPlaque | | 560 | 3500 | No | BrandB |
| DentalChew | Treat | Dog (small) | | chicken | | dentalPlaque | | 180 | | | BrandB |
| JointSupplement | Supplement | Dog, Cat | | | | hipDysplasia, arthritis | | 450 | | | BrandB |
| DeSheddingBrush | Brush | Dog, Cat | | | | hairball | | 290 | | | BrandA |
| StainlessBowl | Bowl | Dog, Cat | | | | | | 120 | | | BrandB |
| RopeToyLarge | Toy | Dog (large) | | | | | | 150 | | | BrandB |

`StainlessBowl goesWellWith LightDogChickenWet, KidneyCareCatWet`.

### 8.2 Pets

Only the **asserted** facts are entered. Everything in the "Inferred" columns is produced by the reasoner.

| Pet | Species | Breed | Age | Weight (kg) | Environment | Activity | Neutered | Condition |
|---|---|---|---|---|---|---|---|---|
| Mali | Cat | persian | 9 | 4.5 | indoor | lowActivity | true | |
| Buddy | Dog | labrador | 4 | 30 | outdoor | highActivity | false | chickenAllergy |
| Momo | Dog | shihTzu | 10 | 6 | indoor | lowActivity | true | |
| Leo | Cat | siamese | 2 | 4 | outdoor | highActivity | false | |

| Pet | Inferred coat | Inferred size | Inferred life stage | Inferred risks | RER (kcal) | Daily need (kcal) |
|---|---|---|---|---|---|---|
| Mali | longHair | | senior | hairball, kidneyDisease, obesity | 205 | 246 |
| Buddy | shortHair | large | adult | obesity, hipDysplasia | 970 | 1746 |
| Momo | longHair | small | senior | dentalPlaque, obesity | 250 | 400 |
| Leo | shortHair | | adult | none | 190 | 266 |

Leo is the control case: an outdoor, active, short-haired cat with no breed predisposition, so no risk rule fires.

---

## 9. Competency questions and queries

Queries are written for the **Snap SPARQL** tab in Protégé, which sees inferred facts. All results below were checked against the ontology after running Pellet.

Every query starts with:

```sparql
PREFIX : <http://www.example.org/petshop#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
```

### 9.1 Simple competency questions

These are answered from asserted facts alone. They still work with the reasoner off, apart from type checks on parent classes such as `PetFood`.

**S1. Which products go well with a specific product?**

```sparql
SELECT DISTINCT ?other WHERE { :StainlessBowl :goesWellWith ?other . }
```

Result: KidneyCareCatWet, LightDogChickenWet

**S2. Which accessories suit a pet of a specific size?**

```sparql
SELECT DISTINCT ?toy WHERE { ?toy a :Toy ; :isSuitableForSize :large . }
```

Result: RopeToyLarge

**S3. Which products are recommended for a specific health condition?**

```sparql
SELECT DISTINCT ?product WHERE { ?product :isRecommendedFor :hairball . }
```

Result: DeSheddingBrush, IndoorCatChickenLight, SeniorCatSalmonDry

**S4. Which products are suitable for both dogs and cats?**

```sparql
SELECT DISTINCT ?product WHERE {
  ?product :isSuitableFor ?c , ?d .
  ?c a :Cat . ?d a :Dog .
}
```

Result: DeSheddingBrush, JointSupplement, StainlessBowl

**S5. Which products of a specific brand cost less than a given price?**

```sparql
SELECT DISTINCT ?product ?price WHERE {
  ?product :hasBrand :BrandA ; :hasPrice ?price .
  FILTER(?price < 500)
}
```

| product | price |
|---|---|
| KidneyCareCatWet | 65 |
| LightDogChickenWet | 75 |
| DeSheddingBrush | 290 |


Result: AdultDogLambGrainFree, KittenSalmonDry, LargeDogBeefDry, SeniorCatSalmonDry

### 9.2 Complex competency questions

These need SWRL rules first. With the reasoner off, each query returns nothing.

---

## 10. Knowledge sources

- Noy, N. F. and McGuinness, D. L. (2001). *Ontology Development 101: A Guide to Creating Your First Ontology.* Stanford Knowledge Systems Laboratory.
- AAFCO (Association of American Feed Control Officials): pet food nutrient profiles by life stage.
- WSAVA Global Nutrition Guidelines: diet-related conditions and energy requirements.
- Common Pet Health Issues
- Food Allergies in Dogs and Cats
- What are the characteristics of a good pet? – The Institute for Environmental Research and Education
- All pet food brands rated by PetFoodRate
- Manufacturer product catalogs (for example Royal Canin, Hill's Pet Nutrition, Purina): product categories, life-stage and breed-specific lines.
- Stanford Protégé documentation and SWRLTab documentation.
