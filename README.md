# js-interview-qs

1]
	let arr = [1, 3, 4, 5, 6, 4, 4];

function removeAllDuplicates(arr) {
    return arr.filter((data, index) => 
        arr.indexOf(data) === arr.lastIndexOf(data)
    );
}

console.log(removeAllDuplicates(arr));
// Output: [1, 3, 5, 6]
 
 let arr = [1, 3, 4, 5, 6, 4, 4];
let unique = arr.filter((item, index) => arr.indexOf(item) === index);
console.log(unique); // [1, 3, 4, 5, 6]


let Input= [10, 5, 8, 20, 20]
let unique=[...new Set(Input)]
function getVal(data){
    console.log(data.sort((a,b)=>b-a))
}
(getVal(unique))

2]

let arr = [1,2,[3,4],[4,4]]
function arrcheck(arr){
let result =[];
for(let i=0;i<arr.length;i++){
if(Array.isArray(arr[i])){
let val=arrcheck(arr[i]);
result=result.concat(val);
}else{
result.push(arr[i]);
}
}
return result;
}
console.log(arrcheck(arr))
console.log(arr.flat(Infinity));// alternate way

3]

let arr = [1, 3, 4, 5, 3, 6, 7, 3, 7, 4, 3, 2, 3];

let mostRepeated = arr.reduce((a, b, i, arr) =>
  arr.filter(v => v === a).length >= arr.filter(v => v === b).length ? a : b
);

console.log(mostRepeated);

let a=[4,5,6,6,6,6,4,2,1,9,7,4]
let data= a
let op={}
for(let i in a){
    if(op[a[i]]){
        op[a[i]]= op[a[i]]+1
    }
    else{
         op[a[i]]=1
    }
}
const max = Math.max(...Object.values(op));
const keys = Object.keys(op).filter(k => op[k] === max);
console.log("Keys:", keys, "Value:", max);

4]
let arr1= [1,2,3,4,6]
function findThemiss(){
let n=  arr1.length+1;
let sum = (n*(n+1))/2;
let ogSum = arr1.reduce((sum,add)=>sum+add);
return sum-ogSum;
}
	
arr1.push(findThemiss());
console.log(arr1) ;
// [1, 2, 3, 4, 6, 5]

5]

console.log(1 + "2" + "2");  //"122"
console.log(1 + +"2" + "2");  //"32"
console.log(1 + -"1" + "2");  //"02"
console.log(+"1" + "1" + "2");  //"112"
console.log("A" - "B" + "2");  //NAN2
console.log("A" - "B" + 2);//Nan

6]
let a = 0;
let b = false;

console.log(a == b);  //true
console.log(a === b);  //false
console.log(a || b);  // false
console.log(a && b);  //0
console.log(!a == !b);// true

7]

console.log([] + []);  // string ''
console.log([] + {});  // "[object Object]"
console.log({} + []);// "[object Object]"
console.log({} + {});//"[object Object][object Object]"

8]
console.log(typeof null);//object
console.log(typeof undefined);// undefine
console.log(null == undefined);//true
console.log(null === undefined);//false
console.log(null + 1);//1
console.log(undefined + 1);//nan

9]
let count = 0;
console.log(count++); // Prints 0, then count = 1
console.log(++count); // Increments first (count = 2), then prints 2
console.log(count); // Prints 2

10]

console.log([] == ![]); //true
console.log([] == false);  //true
console.log(![] == false);  //true

console.log(null > 0);//false
	console.log(null == 0);//false
console.log(null >= 0);//true

console.log(1 + "1");   // "11"
console.log(1 - "1");   // 0
console.log(1 + true);  // 2
console.log("5" - false); // 5

11]

let str= "hi i am waqar.i am angular developer";
let vovel= ['a','e','i','o','u'];

function getVovelCount(str){
let count =0;
let arr = str.split('')
arr.forEach((data)=>{
if(vovel.includes(data)){
++count
}
})
return count
}

console.log(getVovelCount(str))

// return vovels count  from string

12]

let num=71;
;
function getNum(setNum){
    console.log(setNum)
    let numArr =String(setNum);
let newSum = numArr.split('');
let a = newSum.map((data)=>Number(data)*Number(data));
console.log(a);
let b = a.reduce((acc,sum)=>acc+sum,0);
console.log(b)
if(b >10){
    console.log(getNum(b))
}else{
    console.log(true)
}
}
console.log(getNum(num))




13]

let str ="hi waqar is here but he is unemployed yest what should he do he can get a good job plz helpp him to find the job"
let words=[]
function getData(str){
    let arr=str.split(" ").join('')
    for (let i = 0; i < arr.length; i += 10) {
  words.push(arr.slice(i, i + 10));
}
console.log(words)
    
}


getData(str)

15]

let str = "hi waqar is here but he is unemployed and he needs a job";
let output={};

// make repeated words count store in key and pairs

function getStr(str){
let arr=str.toLowerCase().split(" ")
console.log(arr);
for(let i of arr){
    if(i){
        output[i]=(output[i]||0)+1
    }
}
console.log(output);

}

getStr(str)

16]

let input=  "hi waqar is coding"
// Output: "ih raqaw si gnidoc"

function getStr(str){
    let arr1=(str).split(" ")
    let arr2=[];
    
    for(let i=0;i<arr1.length;i++){
        let str=Array.from(arr1[i]).reverse().join('');
        arr2.push(str)
    }
    console.log(arr2.join(" "))
    
}
getStr(input)

17]

const people = [
  { name: "Alice", age: 30 },
  { name: "Bob", age: 25 },
  { name: "Charlie", age: 35 },
  { name: "David", age: 25 },
  { name: "Eve", age: 30 }
];
{
  25: ["Bob", "David"],
  30: ["Alice", "Eve"],
  35: ["Charlie"]
}



const people = [
  { name: "Alice", age: 30 },
  { name: "Bob", age: 25 },
  { name: "Charlie", age: 35 },
  { name: "David", age: 25 },
  { name: "Eve", age: 30 }
];

function switchArrobj(people){
    let nobj={}
    for(let i of people){
        if(!nobj[i.age]){
            nobj[i.age]=[]
        }
        nobj[i.age].push(i.name)
    }
    console.log(nobj)
}
switchArrobj(people)

18]

const nums = [2, 7, 11,5, 15];
const target = 13;
let output= [];
function data(nums,tar){
   for(let i=0;i<=nums.length;i++){
       for(let j=i+1;j<=nums.length;j++)
       if((nums[i]+nums[j])==tar){
           output.push(nums[i],nums[j])
           return output
       }
   }
  return output
}

console.log( data(nums,target));


19]

let a='fhkfhhficbibui'
let data={}
let output={}

function getData(arr){
for(let i of arr){
    if(!data[i]){
        data[i]=[]
    }
    data[i].push(i)
}
for(let a in data){
    output[a]=data[a].length
}
console.log(data,output)
} 
getData(a.split(''))

//////////
//{
  f: [ 'f', 'f', 'f' ],
  h: [ 'h', 'h', 'h' ],
  k: [ 'k' ],
  i: [ 'i', 'i', 'i' ],
  c: [ 'c' ],
  b: [ 'b', 'b' ],
  u: [ 'u' ]
} { f: 3, h: 3, k: 1, i: 3, c: 1, b: 2, u: 1 }
//
const highestKeys = Object.keys(obj).filter(
  key => obj[key] === Math.max(...Object.values(obj))
);
console.log(highestKeys); // ['4']




20]

console.log("Start");

setTimeout(() => {
  console.log("Inside setTimeout");
}, 0);

Promise.resolve().then(() => {
  console.log("Inside Promise");
});

console.log("End");

//
Start
End
Inside Promise
Inside setTimeout
//


21]

let a = [2, 4, 3, 6, 5];
function getSort(data){
    for(let i = 0;i<=data.length -1;i++){
        for(let j=0;j<=data.length -i-1;j++){
            if(data[j]>data[j+1]){
                let temp=data[j]
                data[j]=data[j+1]
                data[j+1]=temp
            }
        }
    }
            console.log(data)
            }
getSort(a)
 // Output: [2, 3, 4, 5, 6]
 
 let Input= [10, 5, 8, 20, 20]
 let unique = [...new Set(Input)];
 
 function getVal(data){
for(let i=0;i<=data.length-1;i++){
    for(let j=0;j<=data.length-i-1;j++){
        if(data[j]>data[j+1]){
                let temp=data[j]
                data[j]=data[j+1]
                data[j+1]=temp
            }
}
     
 }
 let val=data.reverse()
     console.log(data[1])

 }
(getVal(unique))

 
 
 
 
 
 const fruits = [
    { apple: 4, orange: 7, grape: 3 },
    { guava: 6, lemon: 4, banana: 8 },
    { orange: 5, pineapple: 7, apple: 7 },
];

let fruitSum = {};
for(let i of fruits){
    for(let j in i){
        if(fruitSum[j]){
            fruitSum[j]=fruitSum[j]+i[j]
        }
        else{
            fruitSum[j]=i[j]
        }
    }
}

console.log(fruitSum)

lengt of obj count//



const arr = [2, 4, 11, 6];

let targetSum = 17;

function findTwoNumber(arr, target) {
    for (const data of arr) {
        var difference = target - data;
        if (arr.includes(difference) && difference !== data) {
            return [data, difference];
        }
    }
    return null;
}

console.log(findTwoNumber(arr, targetSum));



// 4. find shortest word in list of array

const words = [
    "caat",
    "saturday",
    "sunday",
    "monday",
    "tuesday",
    "wednesday",
    "thursday",
    "friday",
    "cot",
];

// let shortestWord= words.sort((a,b)=>{
//     return a.length - b.length
// });
// console.log(shortestWord)

function findSmallestWord(arr) {
    return arr.reduce((a, b) => {
        if (a.length < b.length) {
            return a;
        } else {
            return b;
        }
    }, arr[0]);
}

console.log(findSmallestWord(words));

//palindrom array

let arr2 = ["radar", "hello", "level", "world", "madam", "bba", "racecar"];

function findPalindrome(arr) {
    return arr.filter((data) => {
        return data.split("").reverse().join("") == data;
    });
}

console.log(findPalindrome(arr2));


var arr1 = "john".split('');

var arr2 = arr1.reverse();
var arr3 = "jones".split('');
arr2.push(arr3);

console.log("array 1: length=" + arr1.length + " last=" + arr1.slice(-1)); 
console.log("array 2: length=" + arr2.length + " last=" + arr2.slice(-1));



const input = {
  user: {
    id: 123,
    info: {
      name: "Bob",
      hobbies: [null, "reading", ""],
      meta: {
        createdAt: null,
        updatedAt: "2023-01-01"
      }
    }
  },
  session: null
};
function removeNulls(obj) {
  if (Array.isArray(obj)) {
    return obj
      .map(removeNulls)
      .filter(item => item !== null && item !== undefined);
  } else if (obj !== null && typeof obj === 'object') {
    return Object.entries(obj).reduce((acc, [key, value]) => {
      const cleaned = removeNulls(value);
      if (cleaned !== null && cleaned !== undefined) {
        acc[key] = cleaned;
      }
      return acc;
    }, {});
  } else {
    return obj;
  }
}

const cleanedInput = removeNulls(input);
console.log(cleanedInput);



