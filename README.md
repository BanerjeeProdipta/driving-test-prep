# Ontario G1 practice quiz

An interactive practice quiz for the Ontario G1 driver's knowledge test, in a single static page.

- **Quiz:** 77 traffic-sign questions and 123 rules-of-the-road questions, instant feedback, a "missed questions" set, and a 20 + 20 mock test scored against the 80% pass mark.
- **Study list:** every question with its answer, searchable, with an option to hide the answers.
- **Memory helper:** sign shapes and colours, the numbers that get tested (distances, demerit points, alcohol limits, suspensions), and patterns in the answers.

Progress is saved in your browser's localStorage.

Live: https://drivingtestprep-six.vercel.app

## Run locally

No build step. Open `index.html`, or serve the folder:

```sh
npx serve .
```

## Credits

The sign images in `signs/` are cropped from the *Driver's Handbook Study Guide* by Budget Publishing Co., and the questions follow that guide.

The extra-practice sign images in `signs/extra/` are public-domain drawings of the official Ontario (OTM) and Canadian (MUTCDC) signs from [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:SVG_road_signs_of_Ontario): Ra-1 + Ra-1t, Wa-3R + Wa-7t, Wa-39, Rc-9, Ra-4 + Ra-4t, Rb-21, Rb-41 + Rb-41t, Rb-1, TC-21, TC-22, TC-12R, TC-10, Wc-7, Rb-51, MUTCDC RA-6 and the Canada gas station sign. Signs with a plate are stacked into one file.
