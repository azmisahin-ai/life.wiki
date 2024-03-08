# Behavior Driven Development

This is a behavior model and property files written using the Gherkin language for the observation screen behavior model.

First, "Feature" blocks usually represent a set of features or behaviors. For example, we include the properties "behavioral model of living things" and "Observation screen behavior model".

Each "Scenario" block describes a specific behavior or scenario under a feature. For example, the scenario "Convert the message to ATGC symbols and send it with the ping command" refers to the process of converting an organism's message into ATGC symbols and sending it with the ping command.

"Given," "When," and "Then" statements specify the steps of the scenario:

The "Given" steps define the initial state.

"When" steps describe an action or event.

"Then" steps define an expected result.

"Examples" blocks are used to vary the scenarios. For example, to test different states of organisms with gene numbers on different planets.

```gherkin
Feature: behavioral model of living things

   Background:
     Given population: number of living creatures
     Given universe: the area where living and non-living life exists
     Given message: The communication language will be expressed with variations of symbols "ATGC"
     And the universe name=COSMOS must be created


   Scenario: Convert the message to ATGC symbols and send it with the ping command
     Given I have 8 gene
     And 100 planets I lived in time
     And I created a copy 10 times
     And my additional time is 50
     And If my remaining time is 50
     When I translate the message into ATGC symbols
     And I run the ping command
     Then the message is sent successfully

   Scenario: 0. the organism must exist
     Given <planet> was created
     When create <population> organisms with <number_of_genes> genetic units <genes>
     Then show organism information <sample_number>

     Examples:
       | planet | number_of_genes | population | genes           | sample_number |
       | EARTH  | 8               | 1          | [A,T,G,C,A,T,C] | 1             |

   Scenario: 1. the organism's desire to survive (instinct)
     Given <planet> was created
     When create <population> organisms with <gene> genetic units
     Then the organism sends <message> to <planet>

     Examples:
       | planet | number_of_genes | population | message               |
       | EARTH  | 8               | 1          | [A,T,G,C,A,T,C]       |

   Scenario: 2. organism's desire to reproduce (instinct)
     Given <planet> was created
     When create <population> organisms with <number_of_genes> genetic units
     Then the organism sends <message> to <planet>
     Then creates a copy of the organism
     When organism, <copy> sample occurred
     Then show the sample number of the organism

     Examples:
       | planet | number_of_genes | population | message | copy |
       | EARTH  | 8               | 1          | ATGC    | 20   |

   Scenario: 3. basic feature of the organism [1]
     Given <planet> was created
     When create <population> organisms with <number_of_genes> genetic units
     Then the organism sends <message> to <planet>
     Then creates a copy of the organism
     When organism, <copy> sample occurred
     Then show the sample number of the organism
     Then the organism disassembles its genes
     Then the organism ripped its genes into pieces, storing the pieces in the sea of commands
     Then the organism loses its vitality

     Examples:
       | planet | number_of_genes | population | message | copy |
       | EARTH  | 8               | 1          | ping    | 20   |

   Scenario: 4. basic feature of the organism [2]
     Given <planet> was created
     When create <population> organisms with <number_of_genes> genetic units
     Then the organism sends <message> to <planet>
     Then creates a copy of the organism
     Then the organism adds <dna> genes

     Examples:
       | planet | number_of_genes | population | message | copy | dna      |
       | EARTH  | 8               | 1          | ping    | 20   | <random> |

   Scenario: 5. Evolution - Energy
     Given <planet> was created
     When create <population> organisms with <number_of_genes> genetic units
     Then the organism sends <message> to <planet>
     When <planet> sent <message>
     Then there must be <dna> in the incoming <message>
     Then break down the incoming <dna> block
     Then keep the part block to yourself

     Examples:
       | planet | number_of_genes | population | message | copy | dna  |
       | EARTH  | 8               | 1          | ping    | 20   | ATGC |
```

```gherkin
Feature: Observation screen behavior model

   Scenario: Executes independent programlets
     Given Main program is running
     When the monitoring screen is opened
     Then the programlets appear

   Scenario: Arranges individual programlets
     Given Main program is running
     When Edit screen opened
     Then the main program definitions are edited

   Scenario: Manages time
     Given Main program is running
     When Main updates the time
     Then Applies to all subroutines
```
