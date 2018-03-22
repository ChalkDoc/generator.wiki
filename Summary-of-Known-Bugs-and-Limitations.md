# Chalkdoc Update (21/3/2018)
_(By Daniel Cheng and Saneyee Sarkar)_


The aim of this project was to understand and test the current working product built by the past cohort. During the course of our stint, we managed to identify certain limitations of the current application as well as implement fixes and additional features.

## Limitations
We have identified a number of limitations/ bugs as stated below. Some of the bugs are attributed to the limitations of the `nerdamer` package as highlighted in points `2` and `6`. Other limitations would be in handling complex numbers and the sorting mechanics for decimal and non-decimal output.

#### 1. `function getCollisionRisk()` exported from `utilities.ts` and executed in `generator.service.ts` does not effectively employ the ideal method for solving for unknown.

  This function utilises an algorithm to decide which method is to be employed to solve for the unknown. By design intent, there are 2 ways to solve for the unknown:
  * _When the user wants all results to be integers, the following method will be used:_ `generatePermutationsFromList(variables, numberOfProblems, equation)`
  This method generates all possible permutations satisfying the range of values set by the user followed by finding the solution for each permutation. The solution is then checked against the user's requirements to determine if it satisfies the conditions before being printed as a valid result.

  * _When the user wants either one or all results to be in decimals, the following method will be used:_
   `generatePermutationsByRandom(variables, numberOfProblems, equation)`
  This method generates random permutations that falls within the rage of conditions set by the user. The method finds the solution based on the permutations generated. THe output is then checked against the user requirements before being printed as a valid result.

  The problem with `getCollisionRisk` is that the function _does not effectively_ employ the right method to solve for the unknown. For example there is a chance variables with decimal requirements might be passed into the `generatePermutationsFromList` function and vice versa. Although the results for both approaches might still return valid, the more effective method (__proposed solution__) for sorting is as proposed below:

  ```
  solverDecisionTree(variables: Variable[], numberOfProblems: number, equation: string): any[] {
    let totalDecimals = this.calculateTotalDecimals(variables);
    if (totalDecimals == 0) {
      return this.generatePermutationsFromList(variables, numberOfProblems, equation);
    }
    return this.generatePermutationsByRandom(variables, numberOfProblems, equation);
  }

  calculateTotalDecimals(variables) {
    let decimals = 0;
    for (let i = 0; i < variables.length; i++) {
      if (variables[i].decPoint > 0) {
        decimals++;
      }
    }
    return decimals;
  }
  ```

  This method would check if the user requires decimals in the result and decide which solving method to employ.

  __Important Note: We have went ahead to implement the code as shown above and commented out the getCollisionRisk instructions, should there be a need to revert back to the previous version, one can do so by commenting in the previous function.__

#### 2. `function solveForUnknownVariable()` returns either an integer or a fraction instead of an integer or a decimal.
 Currently, `nerdamer` is unable to return solutions in decimal format. The __proposed solution__ would be to use the `math.js` package to convert the solution into a decimal value.

  ```
  export function solveForUnknownVariable(
    randomSet: number[],
    simplifiedEquation: string,
    variables: Variable[]
  ): any[] {
    let answerArray: any[] =[];
    const variablesObject = createKnownValuesObject(randomSet, variables);
    const answer = nerdamer(simplifiedEquation, variablesObject);
    const nerdamerResult = nerdamer(answer).text();
    let decimalAnswerArray: string[] = nerdamerResult.split(/[\[,\]]/);
    for (let i = 0; i< decimalAnswerArray.length; i++) {
      if(decimalAnswerArray[i] !== ''){
        const eachSolution = math.eval(decimalAnswerArray[i]);
        answerArray.push(eachSolution);
      }
    }
    return answerArray; //[121, 12]
}
  ```
  The math.eval() method converts complex / fractions into decimals, a few examples would be:
  * `math.eval((1/6)*(-2+2*sqrt(13))`  => `0.34520398230918`

  * `math.eval((1/8)*(-3+i*sqrt(7)))` => `0.45+5i`

  * `math.eval(3/7)` => `0.42857143`

#### 3. Infinite number is returned when solving certain permutations for quadratic equations.
`ERROR Error: Invalid integer: Infinity` happens when nerdamer tries to solve for 2 answers in a quadratic equation but the input permutation has an invalid value. For example, in the  quadratic equations of `ax^2+bx+c=y`, if `a=0` we know that the solution would be linear. However, `nerdamer` is unable to distinguish that, we suspect that it tries to solve it using the quadratic formula and thus throws and error.

  The __possible solution__ to this could be one of the following:
    * Write a function in `generatePermutationsByRandom` and `generatePermutationsByList` to exempt any 0 values in any unknowns preceding `x^2` or `x^3`. Although his solution might solve the infinity issue, it might still not account for other limitations that nerdamer has.

    * Use another Node Package from [npmjs.com](npmjs.com) to solve for quadratic equations. The downside for this is that the current data structure for variables is optimized for `nerdamer` and employing another package might require a lot of modification.

    * To include a footnote/ alert for users to always uncheck the `allowZero` box when solving for quadratic equations.

#### 4. Decimals Not round off to the desired result for quadratic equations.
_This issue arises only when the user tries to solve for the `x` variable in a non-linear equation._

  Currently the `isValid` method checks if the result from `nerdamer` satisfies the number of decimal places required by the user. However, in the case of solving for quadratic equations, the chances of the result meeting the decimal requirements are very small, the program might return an error before the adequate number of solutions are generated. For example, if the user requires a 3 decimal solution, and the result of a quadratic equation is `[3.22121448493, 4.556949394494]` the function will regard the solution's validity as `false`. Rounding off the number to the nearest decimal isn't correct because the quadratic equation wouldn't work in that case.

  It would be important to consider this issue and how necessary it is as a feature for the product.

#### 5. Program does not recognize imaginary numbers.
While Imaginary Numbers can be generated by `nerdamer` and formatted by `math.js` (eg. in the form of `0.45 + 5i`), the `isValid` or `meetsUnknownVariableSpecification` function does not have a method to recognize and sort imaginary numbers. A potential hack could be to just check the validity of the real portion of the imaginary number (ie. check only `0.45` from `0.45 + 5i`).

#### 6. Nerdamer mistakes `sqrt()` for an unknown variable.
While `nerdamer` can recognize that `exp()`, `log`, `ln` as expressions, it does not recognize `sqrt()` and will consider it an unknown variable.
