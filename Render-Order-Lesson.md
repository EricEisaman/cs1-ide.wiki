**Render Order Lesson**

___

```
import particles from '../../aps/particles';
import renderOrder from '../../com/components/render-order';

export default (()=>{
  
  document.addEventListener('gameStart',e=>{
    
    document.querySelector('a-jukebox').setAttribute('render-order',1); 
    document.querySelector('[log]').setAttribute('particles','type:dust;loop:true;offset:0 -1.5 0');
     
  });  
      
  
})()

```