# The Night Sky
## Celestial Sphere
### Celestial sphere
#### Celestial Poles
We have **North Celestial Pole** and **South Celestial Pole**. The poles are defined as the points where Earth's rotational axis points toward the celestial sphere. If Earth's rotational axis were fixed relative to the distant stars, then the celestial poles would also be fixed, of course. However, Earth's rotational axis slowly precesses, which means its direction in space gradually changes, actually tracing a circle around the ecliptic poles. The angular radius of this circle is around 23.5 degree, which corresponds to the angle between Earth's equatorial plane and its orbital plane(the ecliptic). This is not coincidence; it is physics. We'll talk about this later. Anyway, this also means the celestial poles aren't fixed, although they change very slowly, taking about 26,000 years to complete one cycle.

                 ★
            .         .
         .               .
       ★        ●          ★
         .               .
            .         .
                 ★

                 ● = North Ecliptic Pole
                 ★ = possible positions
                     of North Celestial Pole

> [!NOTE]
> One thing you should notice here. Earth and celestial sphere only share the pole direction(north and south), but not the motion. This means Earth is self-rotating but celestial sphere isn't self-rotating with earth. Conceptually, it's what it is.


#### Precession, Angular momentum and Torque
In ancient times, people had already discovered the **Precession of the Equinoxes**, although they didn't know why it occurred. The word "precession" comes from the Latin "precede", meaning "Something happened earlier than expected." The word "equinox" also comes from Latin, combing "equi(equal)" and "nox(night)", referring to the time of year when day and night are roughly equal in length(in Chinese, it is simply called 春/秋分).

In 1687, Newton used his mathematical and physical theories of mechanics to explain the cause of this precession, showing how Earth's rotational axis changes direction due to angular momentum and torque. From then on, this kind of motion was understood as "precession".

The details of how precession works involve angular momentum and torque, concepts that are widely used in **rigid-body** mechanics. The reason is that a rigid body has constraints that keep relative positions of all its mass points fixed, so we can treat it as a single object rather than considering every mass point individually. Its motion follows two fundamental physical laws(actually, only one, but we separate them into two for convenience): the law of momentum and law of angular momentum.

For example, consider a spinning toy with a fixed pivot and rigid-body properties. If its spinning axis is tilted relative to the z-axis, intuitively, we might expect it to fall over due to gravity. However, the actual behavior is different. Gravity produces a torque whose direction is horizontal and perpendicular to the toy's angular momentum. As a result, the torque changes the direction of the angular momentum horizontally, causing the toy to precess around the z-axis rather than simply falling over.

The key idea is that torque is defined as $\dfrac{dL}{dt}$, which describes how angular momentum changes over time. To fully understand this, we need to consider why angular velocity and angular acceleration can be treated as vectors. First, for linear motion, velocity and acceleration can be treated as vectors. This is easy to understand by considering how they can be decomposed into x- and y- components. For example, a velocity vector (1, 1) can be decomposed into (1, 0) + (0, 1). This means that the motion represented by (1, 1) can be understood as moving in the x-direction at a speed of 1 while simultaneously moving in the y-direction at a speed of 1.

Can Angualar velocity and angular acceleration be understood in the same way? For angular motion, we can use a similar example. Suppose an angular velocity vector points in the direction (1, 1), with a certain magnitude. We can decompose it into (1, 0) + (0, 1), meaning that the rotational effect can be understood as the combination of two rotations: one around the x-axis and one around the y-axis. In other words, we can project the rotation vector onto the x- and y-axes and consider the corresponding components. If angular velocity had this vector property, then angular acceleration does as well.

Using this idea to understand prcession, we can gain a deeper insight into what happens to a spinning toy. For example, suppose a particle rotates around the origin (0, 0, 0) with angular momentum (1, 0, 0). Suddenly, a torque $\tau$=(0, 0 a) is applied, perpendicular to its angular momentum. In this case, the magnitude of its angular momentum tends to remain constant, while its direction changes. If the torque is always perpendicular to its angular momentum, we would observe the angular momentum vector itself rotating around the y-axis.

Let's consider another example. Suppose particle X undergoes the same circular motion and has the same angular momentum (1, 0, 0), but it is located at (1, 0, ). In this case, something important comes into play. Just as linear velocity needs a reference frame, angular velocity also depends on the reference point from which we describe the rotation. We can choose any point as the orgin for describing rotational motion. However, if we apply a torque $\tau$=(0, a, 0) whose direction is defined relative to the origin (0, 0, 0), then it is more convenient to use (0, 0, 0) as the reference point when describing the rotation of particle of X. This is relative to the concept of a rigid body, in which constrains allow us to describe its rotation relative to a fixed pivot point. Anyway, in this situation, we would observe that X's circular motion would...


### Constellations
Stars appear to form recognizable patterns, for example like this below:
★             ★
      ★
   ★       ★
         ★

Of course, this is not necessarily how they are arranged in physical space. It is just their projected view as seen by an observer at the center of the celestial sphere -- which, in this case, is Earth, and we humans are the observers.

But since the stars are so far away, they appear almost static on the celestial sphere. It is very valuable to recognize the patterns they form, as a way of noting direction. Of course, we could just use coordinates -- which we will talk about soon -- like (x, y, z) as direction vectors on the celestial sphere. However, it is like living in a country: you can use (x, y) coordinates to find your way, but you can also recognize buildings, roads, rivers, mountains, and cities to help you recognize the country better.

The ecliptic is the Sun's apparent path across the sky, while the famous **zodiac** is the band of constellations along that path. They are related but not the same thing.

Here's a great [website](https://stellarium-web.org/p/observations) where you can simulate the sky and help yourself remember the patterns of the stars.

For beginners, it's useful to find the constellation **Ursa Major**(大熊座). The **Big Dipper**(北斗七星) which is a seven-star asterism in the Ursa Major, widely used for navigation because its pointer stars Dubhe and Merak lead to Polaris, the North Star. Once you have this rough coordinate in your head, you can find the other constellations in the sky.

> [NOTE!]
> One thing to note here is that, from Earth, you can only see half of the celestial sphere at any given moment if your position is fixed. The reason is that the other half is blocked by Earth itself. You can think of Earth as a huge horizontal ground extending to infinity. More specifically, you can model Earth locally as an infinite horizontal plane. This is a valid approximation because the observer is negligibly small compared to Earth's radius, so the local horizon plane blocks exactly half of the celestial sphere. No matter where you are, you can only see half -- but of course, which half you see depends on your position. For example, if you see a "W" shape in the sky in the Northern Hemisphere, you would see the same thing as an "M" in Southern Hemisphere -- that is, if both observers can see the same constellation. If two positions are exactly opposite each other on Earth, they see mutually exclusive halves of the celestial sphere. Another thing to note is that when I say we see half of the celestial sphere, I mean "at a moment." However, when you talk about how much you can see "over a period of time", things become less simple, because Earth rotates on its axis. Roughly speaking, if you are at the equator, at any one moment you can indeed only see half of the sphere. But because of Earth's rotation, the half you see gradually changes. In a theoretically ideal situation, you could see the entire sphere over the course of whole night. However, if you are at the poles -- north or south -- you will onlly ever see the same half of the sphere, no matter how Earth rotates. In fact, back in ancient Greece, Aristotle wrote his work "On the Heavens" that "there are stars seen in Egypt and around Cyprus which are not seen in the northerly regions." He used this observation to support the idea of a spherical Earth.

### Coordinate systems
For observing objects from a fixed location, telescope pointing and star catalogues. There are two common coordinate systems. 
#### Horizontal Coordinate System
This includes main two parameters: 
- **Altitude h**: The angular distance above the horizon. which is $0\leq h \leq \dfrac{\pi}{2}$. In astronomical/antenna/satellite data, this term is written as "Elevation Angle", sometimes briefly written as "elv". For the ground station/antenna pointing side, satellite receiving very often uses the Horizontal Coordinate System.
- **Azimuth A**: Azimuth tells you which direction along the horizon the object is located. The standard astronomical convention is N=$0$, E=$dfrac{\pi}{2}$, S=$\pi$, W=$\dfrac{3\pi}{2}$

> [NOTE!]
> Horizontal coordinates are observer-dependent. This means that if you and I stand at different locations on Earth, we will generally measure different altitudes and azimuths for the same object. Even if the observer remains at exactly same location, the coordinates will change as Earth rotates. This is why ground stations use this system: their location is fixed. Another point to note is that, from the observer's point of view, the displayed Az/El is simply the instantaneous direction from the observer's location to the satellite, in the local sky. The user does not need to mentally account for Earth's rotation; it is sufficient to follow the Az/El values. However, to produce those Az/El values, the software must transform the satellite's position from an inertial/orbital frame into the observer's Earth-fixed local horizon frame. That transformation includes Earth's rotation. If Earth did not rotate, the same satellite orbit would produce a different sequence of Az/El values over time.

#### Equatorial Coordinate System
This one is more important. It is NOT an observer-dependent system, but an ABSOLUTE system, in the sense that it attempts to use celestrial sphere itself as a static reference frame. Instead of using the observer's location horizon, it uses the celestial equator. It is essentially Earth's latitude/longitude system projected onto the celestial sphere. This system is still the standard and very widely used in modern astronomy.

There are two parameters:
- Declination(Dec, δ): is defined using the same geometric idea as latitude, but on the celestial sphere. Aka, the latitude of celestial sphere. Latitude is specially for earth, and declination is for celestial sphere, but conceptually, they are the same model for different objects. 

For north, δ>0. For south, δ<0.

For the earth, people often say something like "latitude is 30 degree south.". But the mathematical sign convention is the same actually(just not that much used for normal people): "ϕ=−30 degree" means "30 degree S".

- Right Ascension(RA): again, conceptually, just longitude of celestial sphere. But there's one important difference. Earth longitude starts from Greewich meridian as 0 degree and to east 180 degree or to west 180 degree(total 360 degree). RA starts from **Vernal Equinox** and is normally expressed in hours, minutes, and seconds, which means total is: 24h = 360 degree. Example:
``` math
\alpha = 5^h 35^m 17.3^s
```
Therefore:
``` math
1^h = 15\degree
```
``` math
1^m = 15'
```
``` math
1^s = 15''
```

$1'$ here is called one **Arcminute** and $1''$ is called one **Arcsecond**. They all belong to angular degree system. The usage of them is describe the angles smaller than one degree, like this below:
``` math
1\degree=60'
```
``` math
1' = 60''
```

> [NOTE!]
> From a astrophysicist: "As a professional astrophysicist - we use a WACKY set of units, not just arcseconds are weird. Magnitude, for example, (the way we measure "brightness") is a complete mess, the smaller the number, the brighter the object, and it is historically calibrated in relation to a specific star (usually Vega). But there you also get a hint of why our units are so weird - they all stem from conventions shaped by the techniques and instruments used over centuries. Arcseconds go back to the earliest astronomers of ancient cultures, and traditions like that have a strong hold on astronomy. When you have a field as old as astronomy, trying to enforce "better" units gets very tricky, because your entire catalogue of references and records would have to be translated into the new units, and that ALWAYS leads to transcription errors. It's already a horrid mess that we have multiple different systems to record the location of objects in the sky (we have Right Ascension and Declination, but those can be given in radians, arcseconds, minutes, etc etc, all kinds of units, even with different reference points...). In the end, it's just easier to stick with the old system, and maybe translate it to better units when you have to do specific calculations." From another one: "As another professional astrophysicist, I at least do what I can to nudge things in the right direction by giving coordinates in decimal degrees instead of the old standard with degree-arcmin-arcsec on one coordinate axis and hours-minutes-seconds on the other axis." The argument is that the unit is weird because of historical reasons.

The Vernal Equinox(春分) is the point where the celestial equator crosses the ecliptic. However, if we speak of intersection points, there are in fact two. The ecliptic is itself the Sun's apparent path on the celestial sphere, caused by Earth's orbital motion.
* Vernal Equinox — the point where the Sun crosses the celestial equator from south to north. which is the 0h point.
* Autumnal Equinox — the point where the Sun crosses the celestial equator from north to south. which is the 12h point.

However, due to Earth's precession, the Vernal Equinox is not fixed. This means that the zero reference of RA is not fixed. Since the Vernal Equinox itself moves because Earth's equatorial plane precesses, we can choose one particular moment, take the direction of Vernal Equinox at that moment, and use that direction as a permanent reference direction.

But because earth precession, vernal equinox is not fixed, that means the 0 reference of RA is not fixed. Since the Vernal Equinox itself moves because Earth's equatorial plane precesses, we can choose one particular moment, take the Vernal Equinox's direction at that moment, and use that direction as a permanent reference direction. Traditionally, Ptolemy and other ancient astronomists, they did use this idea, not in modern formal system, though.

The modern system now use **J2000.0**

#### ICRS
J2000 is a constant system already, but it's hard to repeat it. The situation is kinda like definition a second. So in 1998, people create ICRS coordinate system. It roughly succeed the system structure of equatorial coordiante system, still using RA and Dec as variables, and aligned to J2000.0 in order to remain compatible with the older system. The only difference is that the reference is no longer the Vernal Equinox. Instead, They did their best to chose the farest stars(mainly Quasars for their extreme energy emission) but still be capable to be observed easily as new reference points. The system is then mathenmatically tied to the old Vernal Equinox direction through these objects.

> [NOTE!]
> Although, we often use two variables Dec and RA to tell the object on celestial sphere. But we often take that object infinitely distant. In short, we only care about "direction" of that object. However, sometimes we need to deal with the real distant, the third variable **Parallax** can be added without problem.

### Angular distance / angular measurement
### Arcsecond
### Astronomical Unit (AU)
- define by International Astronomical Union in 2012 as the mean Earth-Sun distance which is about 149,597,870,700m.
### Parsec (pc)


## Time

### Sidereal day(恆星日)
> [NOTE!]
> There's a very convenient coincidence to keep in mind. Both Earth's rotation about its own axis and it's revolution around the sun follow the **right-hand rule**.

There's one very important thing in this chapter to note: "date" and "time" must be separated. For example, in UTC, we may have a timestamp such as "2010-04-05T00:07:10Z". The symbol T is a separator between the date "2010-04-05" and the time "00:07:10Z". Why is this done? Because time has a precise definition: 1h = 60m, 1m = 60s. However, 1 day is not necessarily to be 24 hours! 1 month is not necessarily 30 days. 1 year is not necessarily 365 days.

**Sidereal day** is the time Earth takes to complete one rotation about its own axis relative to the distant stars -- that is, relative to an effectively absolute reference frame in the universe. It is about 23h56m4s in atomic second(SI seconds)

It's not perfectly 24 hours, the reason will be explained in next chapter solar day.
### Solar day
The reason a sidereal day is only 23h56m4s is that in ancient time, we define a day like...

                  【 direction of distant star ───> 】
  [ Earth ] 1 ────(direction facing sun and distant star)─────────► [ Sun ]
     │                                                   
     │                                                    
     │ (Earth revolute around sun)                      
     │                                                
     ▼                                             
  [ Earth ] 2 ────(already turned full 360 degree, point to distant star, Sidereal day) ───►
     │                                             
     │ need to turn 1 more degree counterclock to face sun again, this is Solar day
     ▼ (roughly 4 minutes)                      

Like the diagram above, a solar day is like above. More specifically, if you observe the sun on earth, a solar day is the time takes the sun pass through meridian twice. A meridan is a longitude of celestial sphere, that longitude is the highest at the sky which means it includes the zenith point(the z axis intersection point of celestial sphere of the observer). 

### A second
Historically, people used the solar day to define the second as 1/86400 of a mean solar day. The reason we use the "mean solar day" is that Earth's orbit around the Sun is not a perfect circle, so its orbital angular speed is not constant(you should review planetary motion to understand this point further). Consequently, the length of a solar day is not constant. We have already discussed that a solar day is about 4 minutes longer than a sidereal day. This is the effect of Earth's revolution. That extra time is not exactly 4 minutes; it varies, for example, 4.01 min, 3.99 min, 4.02 min, for different solar days, because the revolution is not a perfect circle. This is why we used the average -- the mean solar day -- to define the second. 

However, even after accounting for the revolution of Earth, Earth's rotation itself is still unstable, due to earthquakes, tides, weather, and so on. In 1960, the second was defined using the duration of the tropical year of 1900 as a reference. This is the ephemeris second. It is a constant because we chose a specific epoch. But in practice, reproducing that same duration is difficult. Therefore, in 1967, the second was defined using the Cs-133 atmoic transition, which can be easily reproduced: 9,192,631,770 periods of this transition define one second. This is the **SI second**, which was chosen to closely match the ephemeris second. Thus **1 SI second = 1 ephemeris second**.

### A year
We define 24 hours as a day, But how do we define a year?

> [!NOTE]
> One important point to note here is that Earth's rotation about its own axis and its revolution around the Sun are independent motions. Their ratio is not exactly 365, but approximately 365.25

Mostly, there are two ways to define a year:
- tropical year: about 365.2422 days. Defined as the time earth spend to revolute from a equinox to the same equinox again.
- sidereal year: about 365.2564 days. Defined as the time earth spend to revolute from a position to the same position again, relative to distant stars.

Of course, these two years are NOT the same, because of Earth's precession. The Equinox slowly shifts, causing it to occur slightly earlier each time -- it "precedes" its previous position. Earlier arrival means a shorter interval, and it turns out to be earlier by about 20 minutes.

### Sidereal month
This is the time that the Moon takes to complete one revolution around Earth and return to the same position relative to the distant stars. It is about 27.321661 mean solar days.

### Synodic month
This is the time the moon takes to return to the same phase. It is about 29.5 mean solar days. The reason it is longer than the sideral month is that Earth is also revolving around the Sun. After the Moon completes one revolution around Earth, Earthi s no longer at the same position relative to the Sun. The Moon must therefore revolve a little further to face the Sun again and return to the same phase.

One interesting and counter-intuitive point is that you do not always see the Moon at night. When the Moon moves to the position between Earth and the Sun, it is on the daytime side, so at night you cannot see it. In every month, there are few days when you cannot see the Moon.(新月)

There is one more concept called the lunar day, which means the interval from sunrise to sunrise as observed on the Moon. Its duration is exactly the same as synodic month. Roughly speaking, this is because the Moon's rotation period and revolution period are the same. This is not a coincidence, but the result of a serious gravitational effect which is the famous **Tidal Lock** which we are gonna discuss this later.

> [!NOTE]
> The synodic month is not a constant! The reason is that the Moon revolves around Earth, and Earth also revolves around the Sun. So after the Moon has already completed one cycle, it needs to revolve a little further to "chase" the Sun and return to the same phase. This is very similar to the case of the solar day.(But do not confuse it with the solar year -- Earth's revolution does not need to chase anything.) If the Moon's orbit were a perfect circle, then a month would be constant. However, it is not a perfect circle, so its angular speed is not constant. The additional angle the Moon must revolve to chase the Sun is about 29 degree. If you use the Moon's fastest and slowest angular speeds to calculate how long it takes to cover that 29 degree, the results are about 1.97 days and 2.46 days. The difference is about 0.49 days.

For observation, a synodic month are 29.27 days~29.83 days(0.56 days difference). Roughly match the calculation 0.49 days.

### Standard time
### Calendar
#### (pure)solar calendar
Entirely based on the concept of the solar year and the solar day. One year(tropical year) has about 365.2422 days as we mentioned before. One calendar based on this is the **Gregorian calendar**, which is also the most widely used calendar today. It does not directly set a month to 365.2422/12 days, but instead uses the idea of a leap year(閏年), which has 366 days(one extra day in that year). That extra day is added to February. The rule is: leap every 4 years, except not on century years, but leap again on years divisible by 400. The average number of days per year is then:
``` math
365+\dfrac{1}{4}+\dfrac{1}{100}+\dfrac{1}{400} = 365.2425 days
```

This is very close to tropical year of 365.2422 days. The error is small enough for pratical use.

Other famous ancient civilization that used solar calendar: 
- Ancient Egyptian civil calendar: 12 months x 30 days + 5 days. Total 365 days without leap, slowly getting offset.
- Julian calendar(used by Rome): 365 days, 4 years a leap, average 365.25 days a year, which is the mother of Gregorian calendar
- Yazdegerdi calendar(used by Sasanian persian): 12 months x 30 days + 5 days. Same as Egyptian one. 
- Jalali Calendar(created by muslim around 11AD): it fixed the offset problem of Yazdegerdi calendar by adding rules of leap year which is four leaps for every 33 years. More precisely, 5, 9, 13, 17, 21, 25, 29, 33 leaps for every 33 years.
- Maya Haab calendar: 18 months x 20 days + 5 days. Totaly 365 days without leap, slowly getting offset.

#### (pure)lunar calendar
Entirely based on the concept of the synodic month, it has 12 months per year(very roughly matches the tropical year), so you would have about 354 days a year. This causes the calendar to drift by about 11 days every year. After 33 years, it will have drifted by a whole year! This makes the calendar impossible to track(and actually doesn't care) about seasons and weather, etc. Since this reason, a pure lunar calendar is rarely used by most civilizations on earth.

The famous ones:
- Islamic/Hijri Calendar(broadly used by muslim even nowaday): This calendar doesn't care about seasons and weather, only cares about moon phase.

#### Lunisolar calendar
Basically, this tries to define the month by moon's phase and define year by solar tropical concept. The reason is that in pure solar calendar, moon phase would be getting offset. The rules are very simple, it also uses the leap year. For a non-leap year, it follows exactly the rule of pure lunar calendar(roughly 354 days per year). For a leap year, one extra month is added(roughly 384 days a year).
- Chinese Calendar: cut a tropical year(365.2422 days) to 24 parts(24節氣), the even ones(2, 4, 6, 8...) called "中氣". Because average solar month is 30.44 days and synodic month is 29.53 days. Solar month is roughly longer by 0.9 days. So for example, if 中氣 is the first day of this month, it would be like second or third day next month and so on. When you encounter a month that no 中氣, you add this month as leap month!(so you would have 13 months this year). Under this rule, 節氣 are not match to moon phase. It slowly offset and then turn back(about 19 years a cycle, and so naturally 7 leaps in one cycle average).  
- Greek Calendar:
- Hebrew Calendar:
- Indian Calendar:
- Babylon Calendar:

## Apparent Motion(視運動) of Celestial Objects
**Apparent Motion** is just that the reference frame is based at the center of the observer.

Before Newton, most astronomical activity is observing apparent motion

### Apparent motion of Sun
We talk about this before, including solar day, year, earth revolution, earth spin

### Apparent Diurnal Motion(周日運動) for stars
Apparent diurnal motion of a star is the apparent change in the star’s position on the celestial sphere over one day. Of course we konw that it is caused primarily by Earth’s rotation(spin) about its axis. Roughly spend 23:56. (sidereal day) For example, every celestial objects rise from east and fall to west.

### Apparent Annual Motion(周年運動) for stars
Because sidereal day is about 23:56, so the same constellation came out from the sky is 4 minutes earlier everyday. Notice, the word "earlier" here is not precise, stars and constellations are 23:56 a cycle in celestial sphere. But because earth revolution to sun, the on/off time range of the sky light(sun comes/leave) is about 24:00 which is solar day. Sideal day is shorter than solar day. 

### Apparent position of planets
People use equatorial coordinate system to get apparent position of Planets. Practically, when people use telescope, they won't directly calibrate to J2000.0 but direct recent time, the reason is because even if you calibrate to J2000.0, the motion of earth is not J2000.0! So it slowly offset. Modern telescope would use software to help you calculate the result.
#### Apparent Prograde, Retrograde motion(順行, 逆行)
Planet moves eastward against the background stars. 

This is caused by revolutions of earth and the planets around the sun. The sun would moves eastward everyday(solar day) against the background stars. The reason for this is again because of earth's revolution around the sun. (Since solar day needs more turning degree than sidereal day.) We define this behavior "Prograde".

For the planets in solar system, roughly we can use Kepler's planet motion model, suppose that all planets are circular motion revolute around the sun. We should observe their angular angle $\omega$

``` math
a = \dfrac{GM}{r^2} = \dfrac{v^2}{r}
```

and so 
``` math
v = \sqrt{\dfrac{GM}{r}}
```

and 
``` math
\omega = \dfrac{v}{r} = \dfrac{\sqrt{GM}}{r^{\dfrac{3}{2}}}
```

so $\omega$ only matters by distance r from the sun. That means, roughly speaking, the earth always chases the superior planets(外行星) but always been chased by inferior planets(內行星) 
For the case of superior planets, suppose that superior planet is static, then we would get prograde and retrograde occupy half of the orbit time, the image is like below:
<p align="center">
  <img src="./images/astronomicalObservation_figure_1.svg"/>
</p>

Figure_1

Suppose, that planet has the same angular speed as earth, then we have perfectly eternal prograde. 

Suppose, that planet has a slower angular speed, then when the earth overtaking(catch) that planet in angular angle relative to sun, then it happens retrograde. Retrograde only happens in small angle of range of overtaking, according to the speed difference between earth and that planet. It happens like 順->留(stationary)->逆->留->順. All happens in that small range of angle when catching up. The angular speed of connection line of earth and the planet goes very large in that small range, and then goes down.

In the superior planet cases, retragrade ONLY happens when catching up. The catching moment, we call it opposition(衝日), which is earth on the connection line of that superior planet and the sun.(which means sun, earth, and the planets counstuct into a straight line.) when there comes "superior conjunction(上合)" which is the sun locates between the line of earth and the planet, there's no catching up.

In the case of inferior planet cases, the retrograde ONLY happens when "inferior conjunction(下合, there's no inferior conjunction for superior planets)" which means the planet is on the connection line between sun and earth(this also means superior planets only has superior conjunction). When you check if superior conjunction for inferior planet case, you would see there's no retrograde.

In inferior conjuntion, we should observe "transit(凌日)" on earth, which means we would observe planets flow over the sun in daytime. However, remember that supposed that the orbit of planets are simple circle and disk of orbits are all on the same planes. The truth is not like this, orbit disk of planets are not on the same plane generally. This makes transit not always happen when it comes to inferior conjunction.

#### Retrograde Motion of planets(逆行)
Planet moves westward (backward). We have talked this in prograde.

This is caused by Earth "overtaking" the outer planet.
#### Stationary motion of planet(留)

#### Phase of inferior planet
Mercuy and Venus show phases (like the Moon).

Mercury and Venus show phases (like the Moon) / Caused by internal planets orbiting the Sun and reflecting sunlight.

#### Transit(凌日)
Inner planet crosses the Sun's disk / Caused by the planet passing directly between Earth and the Sun.

#### Opposition(衝日)
Outer planet is opposite to the Sun in the sky / Caused by Earth being directly between the Sun and the outer planet.

#### Conjunction(合日)
Outer planet is in the same direction as the Sun / Caused by the outer planet being on the far side of the Sun.

####  Greatest Eastern / Western Elongation(大距)
Inner(inferior) planet reaches its maximum angular separation from the Sun / Caused by inner planet orbital geometry. It like below:
<p align="center">
  <img src="./images/astronomicalObservation_figure_3.jpg"/>
</p>
Why do we need even need to know this? Because oftenly, we want to observe the inner planets at Elongation.

Why?

Since, inner planets are on the side of the sun, intuitively, people may think it's not observable. However, remember we talked about the range we can observe of celestrial sphere? it's like below.

<p align="center">
  <img src="./images/astronomicalObservation_figure_2.svg"/>
</p>

So at the moment the sun got blocked by ground horizon(晨/昏之時), you're staring to be capable to observe the celestrial sphere. You CAN observe inner planets as long as it's on the range of the observable area. And since we want observable target angularly separates from the sun as possible, in order to avoid influence of the sun light, Elongation is the best angle we can observe.

### Precession(歲差)
We had already talked about this.

### Apparent motion of the Sun, Moon, and stars

### Diurnal motion(週日運動/視運動)
This is just the so called "every apparent motion caused by earth spin". Two things can be talked about
#### Diurnal Parallax(周日視差)
Since the observer is moving through the spin of earth, and since there's distance from different position on earth, this caused the effect that near celestrial object(like moon) got some small displacement angle relative to far stars.
<p align="center">
  <img src="./images/astronomicalObservation_figure_4.svg"/>
</p>
We have a pretty much the same reasons caused to **Annual Parallax** which I am not dicuss here.

#### Diurnal Aberration(週日光行差)
Diurnal aberration is the slight apparent shift in a star's position caused by the Earth's rotation interacting with the finite speed of light. Because starlight arrives from all directions, the effect is essentially a velocity vector addition between the incoming light (cc) and the observer's rotational velocity (up to ~465 m/s eastward at the equator), which tilts the apparent direction of every incoming light ray toward the direction of Earth's motion. Unlike a uniform shift, this varies depending on the star's position relative to the direction of motion, meaning it slightly distorts the relative positions of the constellations rather than just shifting the whole sky as a single picture. The maximum deflection is about 0.32 arcseconds; while this can be ignored for casual stargazing, it must be precisely corrected in high-precision astrometry to measure true stellar parallax. This effect is distinct from the much larger annual aberration (~20.5 arcseconds) caused by Earth's revolution around the Sun.
<p align="center">
  <img src="./images/astronomicalObservation_figure_5.svg"/>
</p>
We have a pretty much the same reasons caused to **Annual Aberration** which I am not dicuss here.

### Annual motion

### Phases of the Moon
We have already discussed about phases of moon, now we keep going to talk about some other interesting things. 

#### Earthshine
In the new moon, you still can see a little in the dark side of the moon, the reason for this is that the reflection light from sun by earth. A interesting thing is that if you observe earth on the moon, you'll see the eactly the phase of earth as exactly inverse to the phase of moon obsersved from earth.

#### The delay of moon
Because revolution of moon around earth, our moon getting late about 50 minutes every day. This means "Moonrise-to-moonrise interval" is about 24h50m.

#### Tidal Locking(潮汐鎖定)
Picture the Moon as a slightly stretched ball, an ellipse with a long axis and a short axis. In reality the stretch is tiny, only about 2 km in a radius of 1,737 km, but the picture shows the mechanism. Earth’s gravity pulls harder on the end of the long axis nearer to it than on the far end, so the long axis behaves like a compass needle and is tugged toward the Earth–Moon line. If the Moon spins faster than it orbits, its long axis keeps swinging past that line, and Earth keeps tugging it back. Because the Moon’s interior is not perfectly rigid, each swing turns a little of the motion into heat through internal friction. The spin is therefore gradually slowed and the swinging dies out, like a pendulum settling in a thick fluid. Over billions of years the long axis ends up pointing steadily at Earth, which means one rotation takes exactly as long as one orbit (27.32 d). Without that friction there would be no net braking, only endless wobbling around the line.

Tidal locking is mutual, not one-sided. Just as Earth locked the Moon, the Moon raises tidal bulges on Earth that lag slightly ahead of the Earth–Moon line, and the Moon’s pull on those bulges brakes Earth’s rotation (the day lengthens by about 1.7 ms per century) while pushing the Moon outward by about 3.8 cm per year. Earth is simply far harder to lock. It is about 81 times more massive and spins much faster, so there is far more rotational angular momentum to remove, and the Moon’s tidal force on Earth is only about a twentieth of Earth’s tidal force on the Moon. The Sun also raises tides on Earth, about half as strong as the Moon’s despite its enormous mass, because tidal force falls off with the cube of distance, and it also brakes Earth’s spin, but its great distance makes the process just as slow. Both effects would need tens of billions of years to finish the job, longer than the Sun has left on the main sequence (about 5 billion years), so Earth will not actually become locked.

This is not a special case of the Moon, Sun and Earth. Any body deformed by a nearby massive companion, and with some internal friction, is slowly braked until one side faces its partner, and the rate rises steeply as the two get closer (roughly with the sixth power of the separation). Most of the large moons of Jupiter, Saturn, Uranus and Neptune, including Io, Europa, Ganymede, Callisto, Titan and Triton, are tidally locked to their planets, as are Mars’s small moons Phobos and Deimos. Pluto and Charon are locked to each other, so each always shows the same face to the other. Beyond the Solar System, close-in exoplanets such as hot Jupiters are expected to be locked, and their large day–night temperature contrasts fit that picture. Close binary stars also tend to synchronize their spins with their orbits. Earth itself is being braked by the Moon’s tides, losing about 1.7 ms per day per century, but it is far from locked and will not get there on any timescale the Sun’s lifetime allows.

In practice the lock is not perfectly rigid, because almost all orbits are ellipses. The Moon’s spin is steady, but its orbital speed is not: it moves faster near perigee and slower near apogee, so the Earth-facing side swings back and forth like a slowly nodding head. This wobble is called libration. The Moon’s axis is also slightly tilted relative to its orbit, which adds a north–south nodding. Together these swings reach roughly 8° east–west and 7° north–south, and over time they let us see about 59% of the lunar surface instead of exactly 50%. The more eccentric the orbit, the larger the swings, because the gap between the steady spin and the uneven orbital motion grows. Beyond a certain eccentricity, simple 1:1 locking stops being the stable end state. Tidal force grows steeply as the distance shrinks, so the braking is dominated by the closest approach to the Sun, and the spin settles to match the orbital angular speed near that point rather than the average one. Mercury, whose orbit is far more eccentric than the Moon’s (about 0.21 versus 0.055), ends up in a 3:2 spin–orbit resonance, rotating exactly three times for every two orbits.

#### Earth and Sun Tidal Locking
Earth also experiences tidal forces from the Sun, so in principle, the Sun could gradually slow Earth's rotation until Earth becomes tidally locked, with the same side permanently facing the Sun. 

However, this takes long time. The gravitational acceleration produced by the Sun at a distance r is
``` math
g(r)=\frac{GM}{r^2}
```

Consider Earth with radius R, and let the distance from the Sun to Earth's center be r. The near side of Earth is at distance r-R, while the far side is at distance r+R.

Their gravitational accelerations are 
``` math
g_{\text{near}}=\frac{GM}{(r-R)^2}
```

``` math
g_{\text{far}}=\frac{GM}{(r+R)^2}
```

To discuss tidal effect, we compare gravitational acceleration relative to Earth's center. For the near side:
``` math
\Delta g=
\frac{GM}{(r-R)^2}-\frac{GM}{r^2}
```

Since Earth's radius R is much smaller than its distance r from the Sun. we can use the approximation.
``` math
\frac{1}{(r-R)^2}
\approx
\frac{1}{r^2}\left(1+\frac{2R}{r}\right)
```

Therefore, 
``` math
\begin{aligned}
\Delta g
&\approx \frac{GM}{r^2}
\left(\frac{2R}{r}\right)\
&=\boxed{\frac{2GMR}{r^3}}
\end{aligned}
```
So the tidal acceleration is proportional to (1/r^3).

The tidal acceleration produces deformation of Earth. Assuming a linear response, the deformation is proportional to the tidal effect, and therefore approximately proportional to (1/r^3).

Because Earth is not perfectly rigid, the tidal deformation can lag behind the direction of the Sun. The Sun's gravitational field then acts on this displaced deformation, producing a torque that gradually changes Earth's rotation.

The torque is approximately proportional to
``` math
\boxed{\frac{1}{r^6}}
```

Thus, tidal locking depends very strongly on distance.

Although the Sun is enormously massive, it is extremely far from Earth. Its tidal torque on Earth is relatively weak, and the synchronization process takes an extremely long time. Earth has not become tidally locked to the Sun, and it will not happen within the Sun's remaining lifetime.

### Solar and lunar eclipses
There are some interesting things about eclipses

1. The Orbital Intersection (Why they don't happen monthly)
Solar and lunar eclipses do not occur every month because the Moon's orbital plane (the ecliptic of the Moon) is tilted by about 5° relative to Earth's orbital plane. Consequently, during most New Moons and Full Moons, the Moon passes slightly above or below the Sun or Earth's shadow. Eclipses only occur when a syzygy (New Moon or Full Moon) aligns precisely with one of the two "nodes" where the Moon's orbit crosses Earth's orbital plane, creating specific "eclipse seasons."

2. The Elliptical Orbit (Total vs. Annular)
The occurrence of total versus annular solar eclipses is dictated by the Moon's elliptical orbit. When a solar eclipse happens while the Moon is near perigee (closest to Earth), its apparent angular diameter is large enough to completely cover the Sun, creating a total eclipse. Conversely, when it occurs near apogee (farthest from Earth), the Moon appears slightly smaller than the Sun, leaving a bright ring of sunlight visible, which is known as an annular eclipse.

3. The 400x Cosmic Coincidence
The perfect visual match between the Sun and the Moon in our sky is an extraordinary geometric coincidence. The Sun is approximately 400 times larger in diameter than the Moon, but it is also roughly 400 times farther away from Earth. This precise ratio causes both bodies to have an apparent angular diameter of about 0.5°, allowing for the breathtaking phenomenon of total solar eclipses where the Sun's corona becomes visible.

4. The Blood Moon (Rayleigh Scattering)
During a total lunar eclipse, the Moon does not turn completely black; instead, it glows a coppery red. This happens because sunlight passing through Earth's atmosphere is refracted (bent) into the planet's shadow. As it travels through the atmosphere, shorter blue wavelengths are scattered away (Rayleigh scattering), while longer red wavelengths survive and are bent onto the lunar surface. Essentially, a Blood Moon is illuminated by all the sunrises and sunsets on Earth at once.

5. The Supersonic Umbra
The Moon's dark inner shadow (the umbra) sweeps across Earth's surface at supersonic speeds, ranging from 1 to 2 km/s. Because Earth's rotation (about 465 m/s at the equator) is much slower than the shadow's movement, any fixed location on the ground falls into darkness for only a very short time. Consequently, the maximum duration of totality at any single point is less than 7.5 minutes, forcing eclipse chasers to strategically position themselves along the path of totality.

6. The Saros Cycle
The Saros Cycle is an ancient and highly precise period of 18 years, 11 days, and 8 hours that governs eclipse repetitions. After one Saros cycle, the Sun, Earth, and Moon return to almost the exact same geometric alignment (including their nodes and perigee/apogee distances). Because of this near-perfect orbital reset, eclipses repeat in a predictable pattern, allowing ancient Babylonians to accurately forecast future eclipses centuries in advance.

#### Nodal Regression of Eclipses
We know that the Moon's orbital plane is tilted by about 5 degrees relative to Earth's orbital plane, and eclipses can only occur at their intersection points (the nodes). If the relative orientation of these two planes remained fixed in space, the Earth-Sun-Moon alignment would follow a perfectly fixed annual cycle, meaning a solar eclipse on March 1st this year would theoretically repeat around March 1st next year. And we would have two eclipse seasons a year.

<p align="center">
  <img src="./images/astronomicalObservation_figure_9.svg"/>
</p>

However, the lunar orbital plane undergoes PRECESSION relative to the ecliptic pole, causing its nodes to "regress backward" along the ecliptic. Consequently, the true eclipse cycle is not strictly one year; we must account for this nodal regression, which continually shifts the geometry and causes the eclipse seasons to arrive about 19(~18.62) days earlier each year.

<p align="center">
  <img src="./images/astronomicalObservation_figure_8.svg"/>
</p>

YES! Eclipses happen every year! The reason you think they are extremely rare is because of a local versus global perspective. Globally, there are at least 2 to 5 solar eclipses and 2 to 3 lunar eclipses every year (averaging about 2.4 solar eclipses annually).

The misconception of rarity comes from two main factors. First, the Moon's shadow on Earth is incredibly narrow—the "path of totality" is usually only about 100 to 200 kilometers wide. Since 70% of Earth is ocean and much of the land is uninhabited, the shadow often misses populated areas entirely. Second, the media typically only reports "total" or "annular" eclipses, ignoring the frequent partial eclipses that happen over the poles or oceans.

So, while a solar eclipse is a guaranteed annual cosmic event, having a total solar eclipse sweep directly over your specific hometown is indeed a once-in-a-century phenomenon. (By contrast, lunar eclipses are much easier to see because Earth's shadow is huge—half the planet can watch them at the same time!)

Well, it is not accurate to say partial eclipses occur more frequently than total eclipses, because they are not independent events. Geometrically, the umbra (total eclipse) is surrounded by the much larger penumbra (partial eclipse); thus, every total solar eclipse is naturally accompanied by partial eclipses across a vast surrounding area. However, because the umbra is so narrow, it often misses the Earth entirely. An eclipse event is classified as a 'partial-only' eclipse when the umbra passes above or below Earth, leaving only the penumbra to sweep across the surface. Therefore, while total eclipses are always accompanied by partials, 'partial-only' eclipse events do occur more often in the annual global tally than total eclipse events.

<p align="center">
  <img src="./images/astronomicalObservation_figure_6.svg"/>
</p>
<p align="center">
  <img src="./images/astronomicalObservation_figure_7.svg"/>
</p>
An eclipse season is the time window in which a solar eclipse is geometrically possible, obtained by converting the eclipse condition into the Sun’s angular distance from the Moon’s orbital node. An eclipse occurs if the Moon’s shadow, at least its penumbra, touches Earth, meaning the distance γ from the shadow axis to Earth’s center is below about 1.54 Earth radii. Since Earth’s radius subtends about 1° at the Moon’s distance, the new Moon’s ecliptic latitude β must be below roughly 1.5°. The lunar orbit is inclined about 5.1° to the ecliptic, so β ≈ 5.1° × sin Δ, where Δ is the Moon’s angular distance from the node, which at new Moon is also the Sun’s. The most favorable combination of distances and inclination stretches this to the published “major limit” of about 18.5°. The Sun moves relative to the node at about 1.04° per day (360° / 346.62 d, the eclipse year), so the window is about 37° wide, or roughly 35 days (31–37 d depending on distances). Inside the “minor limit” of about 15.4° (a window of about 29.6 d), an eclipse is guaranteed. That window slightly exceeds the synodic month (29.53 d), so every season contains at least one eclipse, which is why there are at least two eclipses per year.

The criterion is deliberately generous: an eclipse counts as soon as the penumbra grazes Earth, even if only a sliver of the Sun is covered. This has three consequences. First, the ends of a season contain marginal partial eclipses, visible only near the poles around sunrise or sunset and with very small magnitude. Second, a central (total or annular) eclipse requires the axis to cross Earth (γ below about 1.0, versus 1.54 for any eclipse), so its window is only about two thirds of the season, roughly three weeks. That is shorter than a synodic month, so a season can pass without a total or annular eclipse. Third, the guarantee of two eclipses per year rests on the generous criterion. Years with only partial eclipses, such as 2025 and 2018, show this in practice.

With all those idea, we can explain **Saros Cycle** which we just mentioned about now. We have said that elicpse season comes earlier 18.62 days per year(solar year). That means about 18.62X19 = 
### Precession

## Actual Motion(真運動) of Celestial Objects

### Actual motion of celestial objects

## Brightness

### Apparent magnitude(視星等)
- Ancient Era(Naked-Eye Ranking):
Introduced by Hipparchus as subjective visual scale. The brightest stars visible to the naked eye were classified as 1st magnitude, and the faintest ones as 6th magnitude, with no mathematical formula behind it.
- Modern/Classical Era(Pogson's Ratio & Vega Standard):
Formalized in 1856 by Norman Pogson, magnitude became a logarithmic ratio based on radiant flux per unit area(irradiance). A difference of 5 magnitudes was strictly defined as a 100-fold difference iin flux(meaning a star with 1/100 the flux of a 1st-magnitude star is 6th magnitude). Vega are established as the 0-magnitude reference star against which all other stars were measured.
- Contemporary Era(AM Magnitude System):
Because Vega's brightness varies slightly across different wavelengths, modern astronomy replaced Vega with a fixed, physical spectral flux density standard(measured in Janskys or Wm^-2Hz^-2) to define 0 magnitude. This eliminates reliance on any single star while remaining closely aligned with the classical visual scale.

Because Earth’s atmosphere and astronomical detectors can only capture specific segments of the electromagnetic spectrum—missing energy emitted in unobservable wavelengths—measuring a star's total integrated brightness directly is impractical and often misleading, as stars with different temperatures peak at different wavelengths. Consequently, astronomers divide the spectrum into isolated wavelength bands (using standardized filters such as B or V) and measure apparent magnitude separately within each band. To ensure a fair, uniform baseline across all these segments, the modern AB magnitude system defines 0 magnitude using the exact same physical spectral flux density—3631 Jy ($3.631 \times 10^{-23}\text{ W}\cdot\text{m}^{-2}\cdot\text{Hz}^{-1}$)—for every single band. Because the zero-point starting line is identical across all wavelengths, equal magnitudes in two different bands directly indicate equal physical energy densities in those respective frequencies. For example, if a star measures 2.0 mag in both the blue (B) and red (R) bands, its true physical energy density is identical at both wavelengths; conversely, a hot blue star might measure 1.0 mag in ultraviolet (U) but 4.0 mag in visible light (V), instantly showing that most of its energy is concentrated in shorter wavelengths.

### Absolute magnitude(絕對星等)
Absolute magnitude (M) follows the exact same band-specific definitions and zero-point standards (such as the 3631 Jy AB baseline) as apparent magnitude (m), but adds a fixed distance condition to remove inverse-square dimming: it is the apparent magnitude a star would have if placed at a standard distance of 10 parsecs (≈ 32.6 light-years) from Earth. Because all stars are compared at this identical distance within the same wavelength band, absolute magnitude measures true intrinsic radiative output (monochromatic luminosity) rather than apparent brightness from afar. For example, a distant supergiant and a nearby dwarf star might share the same apparent magnitude m, yet the supergiant has a much smaller (brighter) absolute magnitude M, immediately revealing that it emits vastly more light intrinsically.

## Distance
### Triangulation(三角測距)
Suppose A and B are two observation points with a known baseline distance AB, and T is the target object. By measuring the angles BAT and ABT, we can determine the remaining angle ATB. Then, using the Law of Trigonometry, we can calculate the distances AT and BT. 

### Parallax(視差)
The parallax method is essentially an application of triangulation, in which the apparent shift in the target's position, viewed from different observation points, provides the angular measurements needed to determine its distance.

For moon distance observation. The two observation points A and B are located at opposite sides of the Earth, with the Earth's diameter serving as the baseline (AB). The Moon is the target object (T). Since the baseline distance AB is known, we can measure the angles BAT and ABT from the two observation points. Using triangulation, we can calculate the distances AT and BT, thereby determining the Moon's distance.

Parallax measurement requires a consistent angular reference between two different observation points. Otherwise, we cannot reliably distinguish the apparent displacement caused by the observer's movement from differences in the measurement reference.

Distant background stars provide a convenient, naturally available calibration reference. Since their distances are nearly infinite compared to the target object's distance, their apparent positions remain almost unchanged between observations. By measuring the target object's angular position relative to these background stars at both observation points, we can determine its apparent displacement.

### Cepheid(造父變星)

# Telescopes & Instruments

## Functions of Telescopes

### Light gathering
### Imaging
### Resolution

## Basic Imaging Principles

### Refracting telescope
### Reflecting telescope
### Advantages / disadvantages

## Telescope Mounts

### Equatorial mount
### Alt-azimuth mount
### Advantages / disadvantages

## Telescope Performance

### Aperture
### Field of view

## Detectors

### Human eye
### Camera

## Radio Telescopes

### Basic radio telescope concepts


# Astronomical Radiation

## Temperature and Radiation

### Temperature and radiation color

## Spectroscopy

### Continuous spectrum
### Absorption spectrum
### Emission spectrum

## Doppler Effect

### Doppler effect


# Observing Environment

## Earth's Atmosphere

### Atmospheric turbulence
### Wavelength limitations

## Observing Sites

### Conditions for a good observing site

## Light Pollution

### Light pollution

## Atmospheric Pollution

### Atmospheric pollution


# other stuff random notes:
The ecliptic is the Sun’s apparent path across the sky, while the zodiac is the band of constellations along that path; they are related but not the same.
