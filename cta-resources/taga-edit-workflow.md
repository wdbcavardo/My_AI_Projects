# TAGA-EDIT-MO | Claude video editing series

Mula sa Creative Mastery. Ito ang workflow at mga prompt na ipinakita sa sampung bahagi ng Taga-Edit series. Kopyahin ang bawat utos sa sariling Claude Code workspace.

## Setup (Parts 1-3)
1. Buksan ang Claude desktop/Code environment at pumili ng sariling video-editing folder.
2. Install Python at Node.js mula sa official sources. Suriin muna ang mga download at permissions.
3. Sa Claude Code, gamitin ang tatlong setup prompts:

> Gawan mo ng Python environment ang folder na 'to.

> I-install mo ang FFmpeg at HyperFrames dito.

> Gumawa ka ng INPUT at OUTPUT folder.

Raw footage sa INPUT; final export sa OUTPUT. Para sa mas detalyadong 3-prompt editor setup, tingnan ang [AI Video Editor](../ai-video-editor/).

## Exact prompts mula sa captions (Parts 4-10)

### Part 4

> Gumawa ka ng skill na ang name ay taga-edit.

> Yung raw video, nasa INPUT folder. Yung final video, i-save mo sa OUTPUT.

### Part 5

> I-add mo sa taga-edit na kaya niyang i-cut ang mga silent parts ng video.

> Gawin mong mas sensitive, maliit lang ang margin, pero wag mong i-cut yung mahinang boses.


### Part 6

> I-add mo sa taga-edit na kaya na rin niyang maglagay ng captions.

> Gawin mong italic, maliit, nasa baba, tapos kulay green.


### Part 7

> Gamitin mo lang yung kinetic text pag may ine-emphasize ako.

> Damihan mo pa, i-design mo yung captions, gawin mong mas engaging.

> Lagyan mo ng SFX every time may lumalabas na text or shape, pero mahina lang.


### Part 8

> I-add mo sa taga-edit ang background music. Kunin mo sa MB folder.

> Gamitin mo yung second music.

> Wag mong lagyan ng ducking.


### Part 9

> Ilagay mo yung logo ko sa top right ng video.

> I-color grade mo yung video, gawin mong cinematic.

> Lagyan mo ng slow zoom in at zoom out, pero sa important parts lang.

> Gawin mong mas intense. Fast zoom in, slow zoom out.


### Part 10

> I-join mo muna yung mga clips, in order ng file name.

> Lagyan mo ng transitions in between clips. Ikaw na ang bahala.

> /taga-edit



**Workflow:** piliin ang sariling materials sa INPUT, i-review ang edit at export bago i-post. Para sa music o SFX, gamitin lang ang may pahintulot o sariling gawa. Ang exact commands ay starting points; i-review ang resulta.

[Balik sa lahat ng resources](../README.md)
