# The COKB Model for Knowledge Representation 
Writing by: Son Luu

### 1. Introduction
COKB (Computational Object Knowledge Base), is a knowledge representation technique using Ontology engineering approaching along with object-oriented modeling and symbolic computing.     

The model includes 6 components as below:     
_**(C, H, R, Ops, Func, Rules)**_     

**C**: is a set of Objects. Each object c in C are modeled as (Attr, Fact, Rules), which Attr defines the attributes of the object, Facts defines the current facts of the Object and Rules define its inner rules. 

**H**: The set to define special relations between Objects called Hierarchical relations. It may be IS-A, HAS-A relation. Note that, this component only contains hierarchical relations. The others will be store in R set

**R**: The set to define the relations between Objects as well as its attributes.

**Ops**: The set to define the Operator knowledge components

**Funcs**: The set that defines the Functions components

**Rules**: The set of deductive rules. Each rule r in R has form: **h(r) => g(r)**, which **h(r)** is the hypothesis part and **g(r)** is the goal part.



