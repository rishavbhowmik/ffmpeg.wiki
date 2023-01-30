Typescript version

```ts
class AVRational {
    num: number
    den: number
}

function av_cmp_q(a: AVRational, b: AVRational): number{
    const tmp= a.num * b.den - b.num * a.den;

    if(tmp)                 return ((tmp ^ a.den ^ b.den)>>63)|1;
    else if(b.den && a.den) return 0;
    else if(a.num && b.num) return (a.num>>31) - (b.num>>31);
    else                    return 0;
}

const result = av_cmp_q({num: 720, den: 722 }, { num: 180, den: 180 })
console.log(result)
```