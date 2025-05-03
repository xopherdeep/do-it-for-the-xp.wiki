# Job Classes

Job classes determine your character's abilities, strengths, and approach to completing chores and tasks. The job system is designed as an ecosystem where different roles complement each other in maintaining a productive household.

## Core Job System

```mermaid
graph TD
    %% Base Classes
    Novice(Novice) --> Keeper
    Novice --> Crafter
    Novice --> Scholar
    Novice --> Ranger

    %% Intermediate Classes
    Keeper --> Guardian[Guardian<br/>Protector & Maintainer]
    Keeper --> Caretaker[Caretaker<br/>Nurtures & Supports]
    
    Crafter --> Artisan[Artisan<br/>Creates & Builds]
    Crafter --> Provider[Provider<br/>Supplies & Prepares]
    
    Scholar --> Planner[Planner<br/>Organizes & Designs]
    Scholar --> Sage[Sage<br/>Teaches & Guides]
    
    Ranger --> Procurer[Procurer<br/>Gathers & Collects]
    Ranger --> Explorer[Explorer<br/>Discovers & Adapts]
    
    %% Advanced Classes
    Guardian --> Sentinel[Sentinel<br/>Home Security Expert]
    Guardian --> Engineer[Engineer<br/>Systems Optimizer]
    
    Caretaker --> Healer[Healer<br/>Health & Wellness Focus]
    Caretaker --> Mediator[Mediator<br/>Resolves Conflicts]
    
    Artisan --> Fabricator[Fabricator<br/>Makes Functional Items]
    Artisan --> Designer[Designer<br/>Creates Beautiful Spaces]
    
    Provider --> Chef[Chef<br/>Meal Planning & Cooking]
    Provider --> Quartermaster[Quartermaster<br/>Inventory Management]
    
    Planner --> Strategist[Strategist<br/>Long-term Planning]
    Planner --> Coordinator[Coordinator<br/>Event Organization]
    
    Sage --> Mentor[Mentor<br/>Skill Development]
    Sage --> Researcher[Researcher<br/>Information Specialist]
    
    Procurer --> Harvester[Harvester<br/>Resource Gathering]
    Procurer --> Acquirer[Acquirer<br/>Shopping & Procurement]
    
    Explorer --> Scout[Scout<br/>Finds New Opportunities]
    Explorer --> Troubleshooter[Troubleshooter<br/>Solves Unique Problems]
    
    %% Prestige Classes (with dotted lines)
    Sentinel & Engineer --> |Master Level| Warden[Warden<br/>Home Fortress Master]
    Healer & Mediator --> |Master Level| Guardian_Angel[Guardian Angel<br/>Family Wellbeing Expert]
    Fabricator & Designer --> |Master Level| Architect[Architect<br/>Home Transformation Specialist]
    Chef & Quartermaster --> |Master Level| Steward[Steward<br/>Household Resource Master]
    Strategist & Coordinator --> |Master Level| Director[Director<br/>Family CEO]
    Mentor & Researcher --> |Master Level| Vizier[Vizier<br/>Wisdom Keeper]
    Harvester & Acquirer --> |Master Level| Supplier[Supplier<br/>Resource Network Master]
    Scout & Troubleshooter --> |Master Level| Pathfinder[Pathfinder<br/>Solution Creator]

    %% Specialization connections
    classDef baseClass fill:#ffe6cc,stroke:#d79b00
    classDef intermediate fill:#dae8fc,stroke:#6c8ebf
    classDef advanced fill:#d5e8d4,stroke:#82b366
    classDef prestige fill:#e1d5e7,stroke:#9673a6
    
    class Novice baseClass
    class Keeper,Crafter,Scholar,Ranger baseClass
    class Guardian,Caretaker,Artisan,Provider,Planner,Sage,Procurer,Explorer intermediate
    class Sentinel,Engineer,Healer,Mediator,Fabricator,Designer,Chef,Quartermaster,Strategist,Coordinator,Mentor,Researcher,Harvester,Acquirer,Scout,Troubleshooter advanced
    class Warden,Guardian_Angel,Architect,Steward,Director,Vizier,Supplier,Pathfinder prestige
```

## Job Class Tiers

### Base Classes (Tier 1)
Everyone begins as a **Novice** and can progress into any of the four foundational roles:

* **Keeper** - Maintains and protects the household environment
* **Crafter** - Creates and builds things needed by the household
* **Scholar** - Organizes information and plans household activities
* **Ranger** - Gathers resources and explores outside opportunities

### Intermediate Specializations (Tier 2)
After mastering a base class, characters can specialize further:

#### Keeper Specializations
* **Guardian** - Focuses on home security and infrastructure maintenance
* **Caretaker** - Nurtures family members and supports emotional wellbeing

#### Crafter Specializations
* **Artisan** - Creates physical items and improves living spaces
* **Provider** - Prepares resources and supplies for the household

#### Scholar Specializations
* **Planner** - Organizes schedules, projects, and household systems
* **Sage** - Shares knowledge and provides guidance to family members

#### Ranger Specializations
* **Procurer** - Specializes in acquiring needed resources efficiently
* **Explorer** - Discovers new opportunities and adapts to changing situations

### Advanced Specializations (Tier 3)
With experience in an intermediate role, characters can focus on highly specialized skills:

#### Guardian Paths
* **Sentinel** - Expert in home security, safety protocols and emergency preparedness
* **Engineer** - Masters home systems, repairs, and infrastructure optimization

#### Caretaker Paths
* **Healer** - Focuses on family health, wellness routines, and care during illness
* **Mediator** - Specializes in conflict resolution and maintaining household harmony

#### Artisan Paths
* **Fabricator** - Creates functional household items and handles complex repairs
* **Designer** - Transforms spaces for beauty, comfort and optimized functionality

#### Provider Paths
* **Chef** - Masters meal planning, food preparation, and nutrition management
* **Quartermaster** - Excels at inventory management and resource allocation

#### Planner Paths
* **Strategist** - Develops long-term family plans and systematic approaches
* **Coordinator** - Organizes events, schedules, and complex household activities

#### Sage Paths
* **Mentor** - Develops skills in other family members and provides coaching
* **Researcher** - Gathers and organizes information for family decision-making

#### Procurer Paths
* **Harvester** - Efficiently gathers resources through gardening or bulk acquisition
* **Acquirer** - Masters shopping, budgeting, and finding the best deals

#### Explorer Paths
* **Scout** - Identifies new opportunities, activities, and resources for the family
* **Troubleshooter** - Solves unusual problems and adapts to unexpected situations

### Prestige Classes (Tier 4)
By mastering two related advanced specializations, characters can unlock these powerful hybrid roles:

* **Warden** (Sentinel + Engineer) - Home fortress master with comprehensive protection skills
* **Guardian Angel** (Healer + Mediator) - Family wellbeing expert balancing physical and emotional health
* **Architect** (Fabricator + Designer) - Transforms living spaces with both function and beauty
* **Steward** (Chef + Quartermaster) - Manages all household resources with maximum efficiency
* **Director** (Strategist + Coordinator) - Family CEO handling both long-term vision and daily operations
* **Vizier** (Mentor + Researcher) - Wisdom keeper who both acquires knowledge and shares it effectively
* **Supplier** (Harvester + Acquirer) - Resource network master ensuring the family never lacks necessities
* **Pathfinder** (Scout + Troubleshooter) - Solution creator who identifies opportunities and overcomes obstacles

## Job Class Ecosystem Interactions

The household job classes work together in a complementary ecosystem:

* **Keepers** maintain what **Crafters** create
* **Scholars** plan what **Rangers** will gather
* **Guardians** protect the spaces **Artisans** improve
* **Caretakers** support family members while **Providers** supply their physical needs
* **Planners** create systems that **Procurers** fulfill
* **Sages** develop knowledge that **Explorers** expand

## Job Class Abilities

Each job class provides unique abilities that reflect its approach to household management:

* **Base classes** unlock foundational abilities accessible to all specializations
* **Intermediate specializations** provide focused abilities within their domain
* **Advanced specializations** grant powerful, specific abilities for their niche
* **Prestige classes** combine abilities from multiple domains for synergistic effects

As you gain experience points (XP) and level up within a job class, you unlock more powerful abilities that require different amounts of Magic Points (MP) to activate.

## Switching and Combining Classes

* Characters can switch between unlocked job classes to tackle different household challenges
* Secondary class abilities can be accessed at reduced effectiveness
* Some abilities from different classes can be combined for unique effects
* Family teams benefit from having diverse job classes represented

