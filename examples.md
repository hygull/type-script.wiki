
#### Regular expression - examples

```typescript
> /^[0-9]+$/.test("123")
true
> /^[0-9]+$/.test("123a")
false
> /^[0-9]+$/.test("123#")
false
> /^[0-9]+$/.test("00012")
true
> /^[0-9]+$/.test("+12")
false
> 
> /^(\+)?[0-9]+$/.test("+12")
true
> /^(\+)?[0-9]+$/.test("12")
true
> /^(\+)?[0-9]+$/.test("++12")
false
> /^(\+)?[0-9]+$/.test("-12")
false
> 
> /^(\+|\-)?[0-9]+$/.test("-12")
true
> /^(\+|\-)?[0-9]+$/.test("+12")
true
> /^(\+|\-)?[0-9]+$/.test("12")
true
> 
> /^[a-z]+$/.test("abcd")
true
> /^[a-z]+$/.test("Abcd")
false
> /^[a-z]+$/.test("rishikesh")
true
> /^[a-z]+$/.test("rishikesh67")
false
> 
> /^[a-z0-9]+$/.test("rishikesh67")
true
> /^[a-z0-9]+$/.test("rogert67rendrick1729")
true
> /^[a-z0-9]+$/.test("rogert67rendrick1729@gmail")
false
> /^[a-z0-9]+$/.test("rogert#$")
false
> 
> /^[A-Z]+$/.test("rishikesh")
false
> /^[A-Z]+$/.test("RISHIKESH")
true
> /^[A-Z]+$/.test("RISH1729I")
false
```

#### continue keyword

Example 1

```typescript
/*
    {
        "created_at" : "6 May 2017",
        "aim_of_script" : "Displaying all the numbers(of an array) greater than 60",
        "coded_by" : "Rishikesh Agrawani",
    }
*/

var arr:number[] = [12, 67, 4, 0, 56, 98, 25, 61, 6,-2,70]

for(var item of arr) {
    if(item > 60) {
        console.log(item)
    }else{
        continue  //Continue with next iteration and skip the execution of succeeding statement(s)
    }
    console.log("Programming is awesome.")
}

/*
67
Programming is awesome.
98
Programming is awesome.
61
Programming is awesome.
70
Programming is awesome.
*/
```

Example 2 (Removing duplications from array of integers)

```typescript
/**
    {
        "created_at" : "7 May 2017",
        "aim_of_script" : "Removing duplicates of an array in TypeScript",
        "coded_by" : "Rishikesh Agrawani",
    }
*/

function removeDuplicates(arr:number[]):number[] {
    //Defining a blank array
    let tempArr:number[] = []

    for(let item of arr) {
        if(tempArr.indexOf(item) > -1) {
            //If item already exists then do not add it and continue
            continue    
        }
        tempArr.splice(tempArr.length,  0, item)
    }
    return tempArr
}

//Definintion of main() function
function main(){
    let array = [34, 5, 1, 34, 67, 23, 6, 67, 5, 1, 3, 5, 67, 34]
    console.log("Array1:-")
    console.log(array)
    console.log("Removing duplicates...")
    console.log(removeDuplicates( array ))

    console.log()

    let array2 = [ 3, 55, -1, 66, 67, 34, 67, -33, 55, 5, 1, -33, -1, 5, 67, 3 ]
    console.log("Array2:-")
    console.log(array2)
    console.log("Removing duplicates...")
    console.log(removeDuplicates( array2 ))
}

//Calling starter { main() } function
main()

/**
Array1:-
[ 34, 5, 1, 34, 67, 23, 6, 67, 5, 1, 3, 5, 67, 34 ]
Removing duplicates...
[ 34, 5, 1, 67, 23, 6, 3 ]

Array2:-
[ 3, 55, -1, 66, 67, 34, 67, -33, 55, 5, 1, -33, -1, 5, 67, 3 ]
Removing duplicates...
[ 3, 55, -1, 66, 67, 34, -33, 5, 1 ]
*/
```