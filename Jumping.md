**Jumping**
___

```
export default(()=>{
  
document.addEventListener('gameStart',e=>{
    
  CS1.myPlayer.setAttribute('jump','');
  
  CS1.myPlayer.addEventListener('jump', e=>{
    CS1.sounds.jump.play();
  });
  
  CS1.myPlayer.addEventListener('land', e=>{
    CS1.sounds.land.play();
  });
 
 
     
});  

  
})()


```