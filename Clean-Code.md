All things on refactoring and readability best practices.

Pairing session code notes — 12/01/21

## Chaining ‘&&’ conditions

> condition1 && condition2 && `(<div>Return this JSX</div>)`

If _condition1_ is true the code will move on to _condition2_, but if it is false that _‘&&’_ is a hard stop. Do not pass go, do not collect $200.

## Pseudo Code Methodology
1. Think of write out each condition input and output
   > condition && condition -> output
2. Try to place ones with the same outputs next to each other
   > condition && condition -> result123<br/>
   > condition || condition -> result123
3. Implement new combined condition 
   > ((condition && condition) || (condition || condition))<br/>
   > return result123

## Refactoring Tip
Collapse all layers and inspect each layer of condition at a time.

## Readability Tip
Consistently order the words in conditions.

`if(cpo && isEnabled) return …`<br/>
`if((cpo && fuelType) || (cpo && !unavailable)) return …`

Notice that cpo is the first word in each condition.

## Guard Clauses for React
Use when a condition should prevent the JSX from ever returning.<br/>
`if (!props.warn) {`<br/>
`return null;`<br/>
`}`








