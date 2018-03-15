## Building tooling for Machinate (using Machinate!)

One of the areas where I want Machinate to shine is in having a rich ecosystem of tooling. Here, I'm going to take a stab at building some tooling (a tool I'll call Inspector), but I'll build that tool using Machinate as well. 

This should be a fun experiment in [dogfooding](https://en.wikipedia.org/wiki/Eating_your_own_dog_food), and will put the framework fully to the test. In Machinate I trust!

*I'll be developing on Codesandbox and will have snapshots of my progress available to follow along.*

## Deriving states

Let's start with a mockup and [an empty Sandbox](https://codesandbox.io/s/k9x2v4xw83):

![Inspector mockup](https://file-njmzpttzbp.now.sh/)

Let's first come up with a scheme. A scheme is a JS object defining the different buckets of state in your app. So we'll begin by identifying the different buckets.

We quickly first notice there are 3 different sections in the layout:
1. **Active States / Watch** (this section has to do with examining the state of the Machinate app)
2. **Externals / Blacklist** (this section has to do with asynchronous/impure tasks triggered by a Machinate app)
3. **Transitions** (this section has to do with overseeing/creating transitions that affect the Machinate app)

For items 1 and 2, we notice that only one is visible at a time. Let's model that.

```jsx
const scheme = {
   "State": ["ActiveStates", "Watch"],
   "Externals": ["List", "Blacklist"],
   "Transitions": ["State"]
}
```

Naming these is kind of a subjective art. Here I choose to give Transitions just a single state. Wasn't sure what to call that single State since it doesn't really change, so just called it State for now.



