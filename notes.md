# Speaker notes

## 1. cover

Hi everyone, we are GALACTIX, FTC team 37973 from Galaxy International School in Almaty. In the next few minutes we’ll explain what FIRST and FTC are, show you our robot LIL and how it works, the problems we solved, and how you can join us.

## 2. team

This is our team: twelve people with clear roles. Alikhan leads the team, Akniet leads the build, Alexei leads programming, Ahmet drives, Azhar and Rakhimzhan run the Inspire and outreach side, Radimir runs our social media, and Nurasyl is our mentor.

## 3. first

FIRST is a non-profit organisation started in 1989 by Dean Kamen, the inventor of the Segway. Today it runs in more than 110 countries and has reached over three million students. The idea is simple: make science and engineering as exciting as a sport.

## 4. programs

FIRST has three programs that form a ladder. FIRST LEGO League for the youngest, FIRST Tech Challenge for grades 7 to 12, which is where we are, and FIRST Robotics Competition with huge robots for high school.

## 5. ftc

FIRST Tech Challenge is for students in grades 7 to 12. Every September FIRST releases a brand-new game. Teams design, build and program a robot, then play matches two against two on a 12 by 12 foot field. Points are only half of it: judges also give awards for engineering, design, programming and outreach, based on our portfolio and interviews.

## 6. match

Every match lasts two and a half minutes. The first 30 seconds are autonomous: the robot runs only on the code we wrote. Then for two minutes our drivers control it with gamepads. Alliance partners change every match, so you have to cooperate with teams you just met.

## 7. biobuzz

This season’s game is called BIOBUZZ and it’s part of the FIRST CANOPY season about biodiversity. Robots collect balls called pollen and nectar and launch them into a hive in the middle of the field. When enough land in the top cell, the hive tips over and the alliance gets 20 points. At the end you also fill flowers and park. The video on the right is a real match from our event.

## 8. journey

Personalise this slide: each speaker can say one sentence about why they joined. Some of us already had FTC experience, so this time we started with a plan: design in CAD first, test and measure instead of guessing, and rely on the team rather than one or two strong people.

## 9. goals

Our goals for the season: reach at least a thousand people through STEM and FIRST outreach, build a consistent robot with a smart strategy, and make the team financially sustainable. We also have a growth path for every member: recruits learn the basics, members build and code, and experienced members lead projects and mentor new people.

## 10. timeline

Here’s our season in five steps. The parts arrived and we literally drove them to school in boxes. We designed the robot in CAD, built our own practice field including the hive, assembled the robot, and finally carried it onto the stage at our first competition.

## 11. engineering

This is LIL, our robot for BIOBUZZ, shown here in CAD where colours mark the subsystems. It’s about 44 by 45 centimetres and 38 tall. Everything is built around one ball path: the drivetrain lines up the intake, three paddle stages carry the ball up, and a rotating launcher on the upper level shoots it. Motors sit in the corners so the middle stays free for the balls.

## 12. drivetrain

The drivetrain exists to serve the intake. Mecanum wheels let the driver slide sideways onto a ball without changing direction. The four goBILDA drive motors are mounted vertically in the corners, which keeps the middle of the robot free for the intake shafts. Braces at the bottom stiffen the frame without blocking the entrance, and the battery sits low on the side where it’s easy to replace. With 104 millimetre wheels, one wheel turn moves the robot about 327 millimetres.

## 13. intake

The intake has three stages. Side guides bring the ball in and the first row of paddles grabs it. The second row, about 24 millimetres higher, moves it deeper into the robot, and the third row, 52 millimetres higher again, feeds it to the launcher. Originally we only had two rows, and balls kept getting stuck in the middle, especially the smaller ones. So we added a third stage with five three-spoke paddles that reach further and make contact again before the launcher.

## 14. outtake

The outtake is a rotating turret with a launch wheel. The drivetrain gets the robot into position and the turret adjusts the horizontal aim, so we don’t have to turn the whole robot to shoot. The wheel’s surface speed is pi times diameter times rpm over sixty. Our newest addition is a curved plate moved by racks and pinions: servos rotate the pinions, the racks slide, and guides keep both sides aligned. We are still testing exactly how it affects the shot.

## 15. code

Our software goal is simple: the driver only drives. Aiming and flywheel speed are automatic, we never take a shot we know will miss, and autonomous runs the same way every time. The code is about 10,800 lines of Java with 346 unit tests. One Robot class runs every part in order each loop, and only the subsystems talk to hardware, so we can test the logic on a laptop. Automobile is our own library for following paths.

## 16. auto

In autonomous our robot drives eleven Bézier curves back to back: four intakes, four shooting stops and a park. We draw the route in the Pedro Pathing visualizer, copy the control points into code, convert them to field coordinates, and our Automobile library follows them. The final position is passed to driver control, so the robot always knows where it is, using a goBILDA Pinpoint odometry computer. For shooting on the move we predict where the robot will be when the ball arrives, and a fire gate only lets a ball through when everything is ready.

## 17. cadprint

Nothing gets built without a model first. We design every part in CAD, cut the plywood plates on a laser cutter and 3D-print the small custom parts. Then we assemble, test, find what breaks and do it again. The videos show our real work sessions.

## 18. challenges

Here are real problems we hit this season. Balls got stuck in the middle of the robot, so we added a third intake stage. Shots fired while driving landed behind the target, so the code now aims from where the robot will be. When the hive passed behind the robot, the turret angle jumped from plus 180 to minus 180 and the turret spun all the way round, so the aiming solver now tracks the angle continuously and holds at the limit. And exact 180 degree turns in autonomous could go either way, so we made the follower always turn counter-clockwise.

## 19. compday

Competition day starts early. First the robot goes through inspection, then we meet the judges and talk about our engineering. Then come qualification matches with random partners, alliance selection, playoffs and awards. Between matches we are in our pit fixing the robot. And the whole time the hall is full and loud.

## 20. opportunities

Anyone can start. Younger students can begin in FIRST LEGO League, from grade 7 you can join FTC, and later FRC. FIRST says most of its alumni go on to study STEM. And right here at our school we run the GALACTIX robotics club: you don’t need experience, you just pick what you like — building, coding, design or media — and we teach you.

## 21. join

That’s GALACTIX. If you want to build robots, code them or tell their story, come to the robotics lab and join us, or follow @galactix.ftc on Instagram. Thank you! We’re happy to answer your questions.
