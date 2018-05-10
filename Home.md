### Design and Development

<i>Think fast, think PINBALL!</i>

The physics of a bouncing ball restricted by boundaries and provoked by obstacles is erratic, abundant in variation and fitting for initiating a brainstorming approach to sound design, breaking out of habitual creative processes and sparking new ideas. At its core, ModBounce has been designed with the intent to employ randomness and ambiguity as a resource for creativity. 

The concept of using gaming elements in non-gaming systems to improve user experience and user engagement is informally called "Gamification" (Deterding et al., 2011). In this instance, gamification was sought through the consideration of the classic Pinball game as a metaphor for a synthesiser. However, for the outputs to be somewhat productive, there would have to be a order to the chaos. For example; rather than the static objects to alter or trigger a sound upon collision, wheels are used to allow the user to make intentional parameter changes to a relative degree. Adopting a metaphorical approach to design can aid in removing complexity and abstractness, whilst enabling an interaction more familiar to the user (Blackwell, 2006). An example of this is _SoundBounce_ (Dahl and Wang, 2010), a gesture controlled mobile game which uses a bouncing ball as a metaphor for sound through the mapping and sonificaton of its movements. 

Randomness has progressively become a phenomenon intentionally manufactured by designers to enrich interactive user experience (e.g music shuffling in digital music players), as well as by artists in search of variety and stimulus for creating music (Leong, Vetere and Howard, 2006). In order to manufacture and incorporate a sense of randomness, whilst retaining some user control, the player is represented by a white ball, whilst there are three other "Chaos" balls of randomly generated colours - which respond in opposing directions to the players input. Since there are only four controls (_up, down, right, left_) and four balls, logic only allows for a total of 16 directional combinations. E.g if player moves UP, each chaos ball will move _down_, _left_ or _right_. Chaos balls cannot toggle the gate pads (to prevent unintentional stoppage of sounds), nor do they collide with the players ball as their only purpose is to collide with the parameter wheels and initiate parameter changes without the users direct input. 

Mapping transparency is highly regarded as a critical element in design in order to create ease of use and understanding for the user (Fels, Gadd and Mulder, 2002). On the contrary, implementing a sense of ambiguity, through inexact or indistinct mappings can be considered an opportunity to enhance mystery and broaden the possibilities of the users experience (Beaver, Benford and Gaver, 2003). The absence of typical parameter labelling in ModBounce encourages the user to relieve themselves of habitual choices and possibly achieve a different result by chance rather than taking a calculated approach. 


### Modularity and Customisation

Although sound is currently generated through Supercollider via Open Sound Control (OSC), there are many possibilities for changing the sound source as well as remapping the parameters to personal preference. SynthDefs and buffer sounds within Supercollider are also easily modified by simply changing the synths and audio files in the _buffer_ folder. In this respect, ModBounce itself should be considered a GUI controller which can easily be used with any audio programming environment using OSC. 

***


**References**

Blackwell, A. (2006) The reification of metaphor as a design tool. ACM Transactions on Computer-Human Interaction, 13(4), pp. 490-530.

Dahl, L. and Wang, G. (2010) Sound Bounce: Physical Metaphors in Designing Mobile Music Performances. In In Proceedings of the International Conference on New Interfaces for Musical Expression, New Interfaces for Music Expression (NIME), pp. 178-181.

Deterding, S., Sicart, M., Nacke, L., O'Hara, K. and Dixon, D. (2011) Gamification. using game-design elements in non-gaming contexts. In CHI '11 Extended Abstracts on Human Factors in Computing Systems, New York, NY, USA: ACM, pp. 2425-2428, [online]. [Accessed 10 May 2018]. Available at: <http://doi.acm.org/10.1145/1979742.1979575>.

Fels, S., Gadd, A. and Mulder, A. (2002) Mapping transparency through metaphor: towards more expressive musical instruments. Organised Sound, 7(02), pp. 109-126.

Gaver, W., Beaver, J. and Benford, S. (2003) Ambiguity as a Resource for Design. In CHI '03 Proceedings of the SIGCHI Conference on Human Factors in Computing Systems, New York, NY, USA: ACM, pp. 233-240, [online]. [Accessed 10 May 2018]. Available at: <http://10.1145/642611.642653>.

Leong, T., Vetere, F. and Howard, S. (2006) Randomness as a Resource for Design. In Designing Interactive systems, New York: ACM, pp. 132-139, [online]. [Accessed 10 May 2018]. Available at: <DOI=http://dx.doi.org/10.1145/1142405.1142428>.