# How to create custom items
_We will be using Intellij for this tutorial_

## **1. Create a class**
Create a java class and name it whatever you want.

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/58cfd6b2-d1c6-4693-ad14-984e16186e65)

## **2. Extend EnergeticItem**
Extend it like in the image.

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/13af0726-1ee0-4e6e-ae67-d98f136c91ae)

## **3. Create the 2 constructors**
Intellij will automatically create 2 constructors when its told to. If not, create it like this:

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/c529de8a-c1cd-4bca-a070-eb3c701c2077)

## **4. Modifying 1 constructor**
The constructor you want to modify is the one with "float MaxEnergy". You want to remove the parameter and then put a number in the super(). See image.

# Before

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/8f89e13c-f05f-492e-8e00-ae58e9e75110)

# After

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/9a697438-c577-45dd-8d66-9b6ea6846b2a)

## **5. Overriding required functions**
Intellij tells you which functions you need to override, so override them all. (See image)

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/0964fa19-246f-493e-90f7-c0805a3a54cc)

## 6. Implementing "createItem()"
In this function you want to create the item. Electricity will be handled by the API.
Example:

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/a5b1005e-2bef-480f-ae40-9719d0ddad86)

## 7. Implementing "onRightClick() / onLeftClick()"
These functions are classical Events that you see when using Listeners. You can do anything you want with it.

Example:

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/78dba026-77d8-45b1-97cb-9ea09f85c505)

## 8. Implementing "onEnergyUpdated()"
This is a function that is called when the energy of the item changes. Like the onRightClick() / onLeftClick(), you can do anything you want with it.

Example:

![image](https://github.com/DracoFAAD/EnergeticAPI/assets/80196823/65b6c75c-556e-4332-9ae3-1aa6742d8d91)

## Useful functions
getEnergy() -> Returns the items current Energy

setEnergy(float Energy) -> Sets the items current Energy

getMaxEnergy() -> Returns the items current Max Energy

setMaxEnergy(float Energy) -> Sets the items current Max Energy

subtractEnergy(float value) -> Subtracts current Energy

addEnergy(float value) -> Adds to current Energy

# Supported interfaces

IFluidContainer, IGasContainer, IItemContainer, ITickable