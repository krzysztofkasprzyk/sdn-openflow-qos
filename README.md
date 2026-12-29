# OpenFlow Traffic Prioritization · SDN Lab

A team project investigating how an OpenFlow controller can handle selected traffic differently. A Mininet topology connects two hosts through four switches, while Java controller components inspect packets, install flow rules and collect statistics.

**Technology stack** · Java, Floodlight, OpenFlow, Python, Mininet, iperf

## How it works

The lab connects traffic generation to controller decisions. Generate traffic between the two virtual hosts, inspect how the controller classifies packets and compare switch statistics with the throughput reported by iperf.

## Explore the packet path

[Packet extraction](kt/PacketExtractor.java) → [controller listener](kt/SdnLabListener.java) → [flow rules and queues](kt/Flows.java) → [statistics](kt/StatisticsCollector.java)

## Lab setup

In a Linux Mininet lab with a remote controller configured, load [the topology](topo1.py) using `sudo mn --custom topo1.py --topo mytopo --controller remote`. The Java sources belong in a Floodlight controller project under `pl.edu.agh.kt`. The topology alone does not configure the controller or switch queues.

[Project report](SSP_PROJEKT_2k23.docx) · [Presentation](SSP_QOS.pptx)

## Team and original lab notes


1. Krzysztof Kasprzyk 
2. Norbert Barczyk 
3. Rafał Piwowarczyk 
4. Bartosz Jatczyszyn 
5. Krzysztof Pałka

Topologia:
![image](https://github.com/kkkasprzyk/SSP-2023/assets/31936126/8fdbafe8-1718-4af7-bfe7-aaa3768cf3be)

Literatura:
1. http://delibra.bg.polsl.pl/Content/70526/BCPS-79355_2001_Modele-i-architektur.pdf
2. https://ieeexplore.ieee.org/document/6945296
3. https://ieeexplore.ieee.org/document/8191068
4. https://ieeexplore.ieee.org/document/1209093
5. Wykłady z przedmiotu Jakość obsługi w Sieciach

Generowanie ruchu:
Podejmowaliśmy próby wykorzystania minigenerator w naszym projekcie,jedmak pojawiały się ciągłe problemy z pythonem na floodlight. W związku z czym zdecydowaliśmy się na użycie iperfa do generowania ruchu.

Wstępny schemat działania algorytmu :
![Drawing4](https://github.com/kkkasprzyk/SSP-2023/assets/56090710/fb2b515b-e6ec-41c1-a57f-af2e442f69f2)
