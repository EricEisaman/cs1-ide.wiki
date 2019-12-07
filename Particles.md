**Particles**

___

```
import particles from '../../aps/particles';
import renderOrder from '../../com/components/render-order';

export default (()=>{ 
  
  document.addEventListener('gameStart',e=>{
    
    document.querySelector('a-jukebox').setAttribute('render-order',1); 
    
    CS1.myPlayer.setAttribute('particles','');
    
    CS1.scene.addEventListener('before-remove-player', e=>{
       const p = e.detail.player;
       CS1.myPlayer.components.particles.fireAt(p);
    });
   
      
  });   
      
    
})()  
  

```