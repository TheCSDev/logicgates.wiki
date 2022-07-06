# Wire
The wire component is like the redstone repeater. It extends the redstone signal strength.  
<img src="https://user-images.githubusercontent.com/66475965/159328550-def31e5a-4932-48e4-b7ea-f97c16a2ef63.png" width="70%" height="70%"/>

# Wire turn
The wire turn component behaves the same as the wire component, except it is used to make a 90° turn.  
<img src="https://user-images.githubusercontent.com/66475965/159328968-5065bf8a-1051-4831-b413-3940fd0ce0e8.png" width="70%" height="70%"/>

# And gate
The and gate outputs redstone signal only when both of it's inputs are powered.  
<img src="https://user-images.githubusercontent.com/66475965/159329825-81382bab-87ef-4383-9e8e-7709f56d6ca8.png" width="70%" height="70%"/>

# Not or gate
The not or gate outputs the signal opposite to the or gate.  
<img src="https://user-images.githubusercontent.com/66475965/159330028-e4ff1c76-7e0d-41bd-a021-f6229520fb30.png" width="70%" height="70%"/>

# Exclusive or gate
The exclusive or gate outputs redstone signal only if one of it's inputs are powered. If both inputs or none are powered, there will be no output signal.  
<img src="https://user-images.githubusercontent.com/66475965/159330111-211e0b94-65a6-4d4c-9a06-cd2822b193d5.png" width="70%" height="70%"/>

# Or gate
The or gate outputs redstone signal if at least one of it's inputs is powered.  
<img src="https://user-images.githubusercontent.com/66475965/159330341-ebd1e6a3-a7d5-4169-8a37-3cd9beaa351f.png" width="70%" height="70%"/>

# Not and gate
The not and gate outputs signal opposite to the and gate.  
<img src="https://user-images.githubusercontent.com/66475965/159330417-a16b91b8-423f-4d11-be3c-4120785fa0de.png" width="70%" height="70%"/>

# Not gate
The not gate has only one input and one output. The output is always opposite to the input.  
<img src="https://user-images.githubusercontent.com/66475965/159330499-2e2dd468-a3d4-48fa-9180-362ffc97f7f6.png" width="70%" height="70%"/>

# Exclusive not or gate

<img src="https://user-images.githubusercontent.com/66475965/159330569-4d504da7-c4f2-4d17-ba02-caed0fb3a705.png" width="70%" height="70%"/>

# Set-Reset latch
The set-reset latch has two inputs and one output. One input is used for "set", while the other is used for "reset". When the "set" input recieves redstone signal, the output will turn itself on and remain on, and when the "reset" input recieved redstone signal, the output will turn itself off and remain off.  
<img src="https://user-images.githubusercontent.com/66475965/159330660-3c5ed1de-3a48-4eca-ad8e-03844bf49b5e.png" width="70%" height="70%"/>

# Data latch
The data latch also has two inputs and one output. One input is used for "data" (aka 0 or 1), while the other is used for "store". When the "store" input recieves redstone signal, the output will turn itself to whatever the "data" input is, and it remain that way.  
<img src="https://user-images.githubusercontent.com/66475965/159330704-678fc269-d838-4306-a927-62e3c8c394c2.png" width="70%" height="70%"/>

# Logic gate clock
A [clock generator](https://en.wikipedia.org/wiki/Clock_generator) is a component that emits [clock signals](https://en.wikipedia.org/wiki/Clock_signal) at a given frequency. This redstone component will constantly emit a short redstone signal at a given frequency, so long as the clock is powered. Right click the clock to change it's frequency.<br/>
![Sprite-0001](https://user-images.githubusercontent.com/66475965/177542885-1fec25d6-25c5-4788-81bc-d380c5b837e2.png)<br/>
*This is a temporary placeholder image for now, until I get a better one.*
