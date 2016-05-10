### Module description:
This module was created to re-calculate all the composite scores of the ghana event.

### Explaining of the Composite Scores:
* The CS denominator is the sum of all the denominators of the related questions and from its children.

* The CS numerator is the sum of all the (numerator*factor(from value)) 
by each question related with that CS, and from its children.

* The factors are the dataValue factor(for example Yes factor 1 No factor 0).

* If a Question is parent and isn't selected, the child questions aren't added to the CS denominator.

The Question scored was: 
DROPDOWN_LIST(1), DROPDOWN_LIST_DISABLED(10), RADIO_GROUP_HORIZONTAL(8), RADIO_GROUP_VERTICAL(9).

* Exception: In malariaapp if the Composite Score root not exist, the main score is the average of all Composite Score without children, but for the Composite Scores the score never was the average.

### Example:
If questions 1,2,3,4 are in the CS 1.1.1 and the Q5 in the CS 1.1.2:
(For example, n1*factor1 is question1, n2*factor2 is question 2)

CS1.1.1Score: (((n1*factor1)+(n2*factor2)+(n3*factor3)+(n4*factor4)) / ((d1)+(d2)+(d3)+(d4))) *100

CS1.1.2Score: (((n5*factor5))/((d5))) *100

CS1.1 Score: (((n1*factor1)+(n2*factor2)+(n3*factor3)+(n4*factor4) + (n5*factor5)) / ((d1)+(d2)+(d3)+(d4) + (d5))) 
*100

### Other example more visual:
![CompositeScore example](https://cloud.githubusercontent.com/assets/5302538/15145973/e56b5f34-16b8-11e6-95ea-94a953100fff.png)
