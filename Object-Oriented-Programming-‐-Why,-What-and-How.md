# Object Oriented Programming 
## Scope
A very quick guide to the _10 golden rules_ Object Oriented Programming with practical examples as to why it is still applicable in the modern fast paced environment 

**What**
`-- Its not the answer to everything but helps to understand from an abstract perspective the reasoning behind many programming languages; C#, C++, Java, Python`

**Why**
`-- It helps people working together in a team have a common structure to writing software. Modern languages like Python/Javascript etc are good at allowing teams to produce alot in the modern world but with hindsight the software can be better organised. Allowing seamless handover and or maintenance.`

**How**
`-- this article will explain how`

## Principles
The _10 golden rules_ of Object Oriented Programming are high level guiding principles. These rules are a guide on the core themes in OOP; **abstract** & **encapsulate**

One of the advantages of abstract thinking allows software to be better **decoupled**. _Typically_ decoupled software is better **organized**. This allows for easier maintenance and others to find the parts of code that need changing, (well when done with some level of pragmatism)

The 10 golden rules assist in organizing software and are split across;
#####  `Class Design - managing state & behavior`
* `1. Open/Close Principle`
  - open for **extension** closed for **modification**. In other words instead of constantly changing the code to cater for different behaviour or specific states. **Inherit** and then **extend** the code. (example is **Python Closures**)
* `2. Liskov Substition Principle`
  - a subclass should be substitutable for its parent. So, when **extending** do not introduce **behaviour** or **state** that contradicts the parent class
* `3. Dependency Inversion`
  - Use interfaces or abstract classes as intermediary between modules/libraries
* `4. Interface Segregation`
  - Split interfaces into more specific ones rather than one interface catering for everything. Also, instead of having one class that does everything, **split** the class into **multiple classes segregating** the specific state and behavior.

#####  `Package Design - organisation and overview of classes`
* `5. Reuse Release Equivalency Principle`
  - “the granule of reuse is the granule of release.” Any piece of software intended for reuse should also be versioned, documented, and released as a coherent unit. _Meaning, software should be tracked/versioned._
* `6. Common Closure Principle`
  - classes/code which tend to change together, for the same reasons and at the same time, should be packaged together into a single component/library/module
* `7. Common Reuse Principle`
  - classes and modules that are typically reused together belong together. Minimising dependencies across modules/packages. So, releasing one change does not mean updating multiple modules/libraries.


#####  `Package Cohesion - architecture/interactions`
* `8. Acyclic Dependancies Principle`
* `9. Stable Dependancies Principle`
* `10. Stable Abstractions Principle`

## Practicality 
Although Class design is core to OOP `not everything needs to be implemented as a class` (python closure example below). This section simply gives a guide to the human imagination as to, how code could be structured


### Class Design
A class name is typically a **Noun**. The methods on the class are typically the actions for that Noun, these actions are actually **Verbs**. A class is then managing **state** of that **Noun** via the methods/actions/verbs. This in turn controls the **Behavior** so, also changing the **state**.

#### Class example
First a db query via a set of functions. **Functional** programming to managing state & behavior 

```
def createConnection(...):
 ..
 ..
 return conn

def runQuery(query, conn=null):
 ..
 if conn is null:
   conn = createConnection(...) # maybe some global parameters username/password from a file?
 ..
 resultDf = sqlAPI(conn, query)

 closeConnection(conn)

 return resultDf

```

Now a DB query via a class. Class managing state & behavior 

```
class DBQuery:
  def __del__(self):
    closeConnection(self.__dbConn)

  def __init__(self):
   self.__createConnection(..)

  def __createConnection(...)
    self.__dbConn=createConnection(...)

  def runQuery(query):
    sqlApi(self.__dbConn,..)

db=DBQuery(...) #db automatically initialised
db.runQuery(query)
# db connection automatically closed no code required 
```

This concept above can be extended to think that a class has **state** that is **private** and that state is managed via the actions/methods on that class. This way a class **encapsulates** both **state** & **behavior**.
#### Examples 
##### Finance
Mathematical model of a **Derivative**: class **Swap** or **InterestRateSwap** (see **QuantLib** good example of structure for reusability maybe not efficient but one can get up to speed very fast). The methods **getCashFlows**, **getPrice**, **getFixedLegs** or **getfloatingLegs**. The methods can actually hook into another class that does the actual calculation, fixed & floating legs are actually generic to many instruments. So, even without classes using the **Open/Closed** principle with **Python Closure** the same can be achieved, more on that later.

##### Unity Game Engine
Implementing a class using the **UnityEngine** interface/API, inherits from **MonoBehaviour** and implements a character class **Zombie** (Noun). The **Zombie** class can has the actions (Verbs) **Walk**, **Kill** and private **state** boolean variable **isAlive**, (Behavior).

#### Option Pricing - using Python Closure
`Not everything OO is with classes` Monte-Carlo price path is based upon GBM process below example using `Python Closure`
* SpotPrice * exp( (mean-volatility^2/2)*t  + volatility * disturbance )

```
  def simulateGBMPricePath(volatility=0.3, growth_rate=0.05, deltat=0.5, numSimulations=10000, seedStart=1):
     def GBMSimulation(price):
      ## already defined
      ##  volatility=0.3, growth_rate=0.05, deltat=0.5, numSimulations=10000, seedStart=1 
      # Seed gives us a consistent set of simulated returns
      mexp = np.vectorize(m.exp)
   
      np.random.seed(seedStart)
 
      # generate random variables with 0 mean and standard deviation of 1
      z = np.random.normal(loc=0, scale=1, size=numSimulations)
  
      ## Geometric Brownian Motion process 
      # SpotPrice * exp( (mean-volatility^2/2)*t  + volatility * disturbance )
      # calculate the above in steps
      returns = (growth_rate-(volatility*volatility)/2)*deltat + volatility*z*m.sqrt(deltat)
      result=mexp(returns)  
      simulation=price*result
    
      return(simulation)
   
     return GBMSimulation

  def europeanSimulationPricer(simulation, strike, growth_rate=0.05, deltat=0.5):
    discountFactor = m.exp( -growth_rate*deltat )
  
    ## Now take all samples and find the average value where the price meets our expected condition
    callPrice = (simulation - strike) * discountFactor
    putPrice  = (strike - simulation) * discountFactor
 
    callPrice[ np.where( callPrice <= 0) ] = 0
    putPrice[ np.where( putPrice <= 0) ] = 0
   
    df=pd.DataFrame({'Call':[ callPrice.mean() ], 'Put':[ putPrice.mean() ] })

    return(df)

  # use encapsulated Geometric Price Path simulator initial price path
  pricePath=simulateGBMPricePath(volatility=volatility, growth_rate=growth_rate, deltat=deltat, numSimulations=simNum)

  # now run for a specific starting price
  simulatedPath=pricePath(spotPrice)

  # Extract option price from sample 
  europeanSimulationPricer(simulatedPath, strike, growth_rate=0.05, deltat=0.5)

```

#### Package design

These rules probably do not need much of an explanation, example.e.g. issue tracking, release summary, versioning, documentation so much out there.

Also, structuring code & minimisng dependancies .e.g. Is loading or using some tiny feature from a large framework really necessary?

Key point to this section is it's required to fulfill `OOP because OO is designed for re-use`

#### Package Cohesion
```
class StochasticPricer{
  public:
  virtual void generateStochasticReturns()=0
}
```
