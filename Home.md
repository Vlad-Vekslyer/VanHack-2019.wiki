Welcome to the VanHack-2019 wiki!

## ROLES

- Signup
- Choose location
- Pick a dog
- Schedule
- Confirm

## Models

```
User : {
    name: string,
    age: number,
    dogsWalked: Dog [],
    profilePic: string // image link
    }
Dog : {
    name: string,
    age: number,
    album: string [], // an array of image links
    profileDesc: string,
    availableTimes: Date [], // JS date instances
    profilePic: string, // image link
    profileVid: string, //video link
    walks: Walk[]
  }
Shelter : {
    name: string,
    geoCoordinates: {aptitude:  string, longitude: string}
  }
Walk : {
    time: Date,
    walkers: User [] // people taking the dog to a walk
  }
```