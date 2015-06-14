## 1. Presentation 

> Vitamio is an open multimedia framework for Android and iOS, with full and real hardware accelerated decoder and renderer. With its simple, clean and powerful API, Vitamio has attracted lots of developers' attention in the world.

[Vitamio Official Website](https://www.vitamio.org/en/)

## 2. Why did we used Vitamio ?

The video stream delivered by the drone is a MPEG stream (H.264) transmitted through the TCP protocol on the socket 5555.
Finding an API for decoding a H.264 stream is not very complicated. 

The real problem is the Pave(Parrot Video Encapsulation) header on the stream.
Rather than simply streaming a video encoded in H.264, Parrot (the drone's creator company) has decided to add a customized header to the video stream, the Pave, making the decoding of the video stream quite complicated and we didn't have enough documentation and knowledge to create a PaVe parser. 

While searching a solution to this problem, we found out that this Vitamio Library can decode very easily the video stream delivered by the drone, so rather than taking more time and effort to create a Pave parser we used this library to grab and process the video stream in the application.

## 3.Vitamio Stucture
