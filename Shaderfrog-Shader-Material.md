# Shaderfrog Shader Material
____

```
export default (() => {

  function shaderfrogSphere(offset,shaderName) {
    shaderName = shaderName || 'Thruster_Shader';
    const t = document.createElement("a-sphere");
    t.setAttribute("radius", "0.6");
    t.setAttribute("position", offset);
    t.setAttribute("shader-frog", `name:${shaderName}`);
    return t;
  }


  document.addEventListener("gameStart", e => {
    

    //CS1.shaderfrog.Thruster_Shader.uniforms.backgroundColor.value.r = "0.2";
    //CS1.shaderfrog.Thruster_Shader.uniforms.backgroundColor.value.g = "0.4";
    //CS1.shaderfrog.Thruster_Shader.uniforms.backgroundColor.value.g = "1";
   
    ship.appendChild(thruster("0 2 -4"));
   
  });


```
