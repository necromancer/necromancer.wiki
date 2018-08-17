Necromancer has been built using web technologies: We use Vue JS (taking advantage of its reactive DOM) along with Electron to distribute it over different platforms. For that, we use the quick boilerplate [Electron-Vue](https://github.com/SimulatedGREG/electron-vue)

Also we use `yarn` as dependency manager.

Clone
----
First, clone the repository by:
```sh
$ git clone https://github.com/necromancer/necromancer.git
```
Select branch
----
Then select desired branch (stable `master` or unstable `develop`). So:
```sh
$ cd Necromancer
$ git checkout develop
```
or

```sh
$ cd Necromancer
$ git checkout master
```

Run
----
Finally, just run game by:
```sh
$ yarn
$ yarn run dev
```

Build
----
For building game, just run:
```sh
$ yarn run build
```