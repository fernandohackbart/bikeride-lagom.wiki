`docker run -d --name authentication1 --network bikeride-network --ip 172.18.0.41 --dns=172.18.0.100 bikeride/authentication-lagom-impl:0.0.1-SNAPSHOT`

`docker run -d --name biker1 --network bikeride-network --ip 172.18.0.31 --dns=172.18.0.100 bikeride/biker-lagom-impl:0.0.1-SNAPSHOT`

`docker run -d --name ride1 --network bikeride-network --ip 172.18.0.61 --dns=172.18.0.100 bikeride/ride-lagom-impl:0.0.1-SNAPSHOT`

`docker run -d --name track1 --network bikeride-network --ip 172.18.0.51 --dns=172.18.0.100 bikeride/track-lagom-impl:0.0.1-SNAPSHOT`
