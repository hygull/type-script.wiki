#### Printing numbers from 1 to 10 using for loop
```javascript
for(var i:number=1; i<=10; i++){
   console.log(i)
}
/*
1
2
3
4
5
6
7
8
9
10
*/
```
#### Printing numbers from 1 to 10 using while loop
```typescript
var i:number = 1

while(i<=10)
{
	console.log(i)
	i += 1
}
/*
1
2
3
4
5
6
7
8
9
10
*/
```
#### Printing numbers from 1 to 10 using do-while loop
```typescript
var i:number = 1
do
{
    console.log(i)
    i += 1
}while(i<=10);
```

#### Printing array elements using for loop
```javascript
var arr:number[] = [34, 67, 89, -56, 98.45, 0, 65]
for(var i=0; i<arr.length; i++){
	console.log(arr[i])
}
/*
34
67
89
-56
98.45
0
65
*/
```

#### Printing array elements using for/in loop
```typescript
var arr:number[] = [34, 67, 89, -56, 98.45, 0, 65]
for(var index in arr){
	console.log(arr[index])
}
/*
34
67
89
-56
98.45
0
65
*/
```