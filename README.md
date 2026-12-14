Stefan's Tech Tips

A single-page website for Stefan's Tech Tips, a drop-off PC and laptop repair workshop in Hermanus, Western Cape, South Africa. Live at stefantechtips.netlify.app.

The site lists fixed labour rates (R150 to R500), lets visitors estimate a total, and lets them send a drop-off booking request. Contact is also available through WhatsApp, phone and email.

Tech stack
Part	What it is used for
HTML5	One self-contained index.html file, no build step
Tailwind CSS (Play CDN)	All layout, spacing, colours and responsive styling
Font Awesome 6 (CDN)	Icons (services, WhatsApp, phone, etc.)
Plus Jakarta Sans (Google Fonts)	Typography
Vanilla JavaScript	Mobile menu, calculator, FAQ accordion, booking form, owner dashboard
Inline SVG	The logo (no image file needed)
localStorage	Stores booking requests in the browser

No framework, no npm, no bundler. Open the file in a browser and it works.

How it was built
Layout and styling. Every section is plain HTML with Tailwind utility classes. A custom theme is defined in the tailwind.config block at the top: a brand blue palette, a navy dark palette for backgrounds, cards and borders, and Plus Jakarta Sans as the default font.
Dark theme. The body background is 
#0b0f19. Cards use navy-card and navy-border. A small glass-panel CSS class gives the sticky header a translucent blurred look.
Responsive design. Mobile-first Tailwind breakpoints (sm:, md:, lg:) handle the layout. The nav collapses into a hamburger menu below md, grids go from 1 to 2 to 3 columns, and a .touch-btn class gives buttons a 44px minimum height on phones.
Logo. The logo is a small inline SVG (circles, rectangles and a path forming a computer), reused in the header, hero card and footer.
Behaviour. All interactivity lives in one <script> block at the bottom of the page.
Page structure
Section	ID	Description
Top bar	n/a	Location and WhatsApp link
Header	n/a	Sticky nav, WhatsApp and call buttons, mobile menu toggle
Hero	n/a	Headline, flat-pricing badge, call-to-action buttons, info card
Services	#services	Six service cards with fixed labour prices
Calculator	#calculator	Tick services to get a labour total
Booking form	#contact	Name, phone, day, time, service, notes
Workshop info and FAQ	#workshop-info	Location, hours, what to bring, three FAQ items
Owner dashboard	#ownerDashboardSection	Hidden table of stored bookings
Footer	n/a	Contact details and copyright
How the JavaScript works
Mobile menu

menuToggle toggles an open class on #mobileMenu. The CSS animates max-height from 0 to 320px. The hamburger icon swaps to an "X" and aria-expanded is updated for accessibility. closeMobileMenu() closes it when a link is clicked.

Service cards: quickBookService(name)

Each "Book drop-off" button sets the service dropdown in the booking form to that service, then smooth-scrolls to #contact.

Cost calculator: updateCalc() and applyCalcToForm()
Each checkbox has data-name and data-price attributes.
updateCalc() sums the prices of all checked boxes and writes R<total> into #calcTotal.
applyCalcToForm() sets the service dropdown to "Custom Combination Estimate", fills the notes field with the selected services and total, and scrolls to the form.
FAQ accordion: toggleFaq(n)

Closes all three answers, then opens the clicked one if it was closed. The chevron rotates with Tailwind's rotate-180 class.

Booking form: handleFormSubmit(e)
Prevents the default form submit.
Builds a booking object (id, timestamp, name, phone, day, time, service, notes).
Reads the stefan_tech_bookings array from localStorage, adds the new booking to the front, and saves it back.
Shows a confirmation toast for 7 seconds and resets the form.
Owner dashboard

Visiting the page with ?admin=true prompts for credentials. If they match, the hidden dashboard section is shown and loadBookingsTable() renders the saved bookings into a table, with a WhatsApp link per customer (South African numbers starting with 0 are converted to 27...). clearBookings() deletes all stored bookings after a confirmation. escapeHtml() sanitises all user-entered text before it is put into the table, which prevents HTML injection.

Run locally
bash
git clone <your-repo-url>
cd <your-repo-folder>
# Just open the file:
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows

Or serve it with any static server, for example npx serve . or python3 -m http.server.

Deploy

The site is hosted on Netlify. Because it is a static site, deployment is: connect the GitHub repo, leave the build command empty, and set the publish directory to the repo root. Every push to the main branch redeploys.

Customising
Prices and services: edit the service cards, the calculator checkboxes (data-price), and the <option> values in the booking form. Keep the three in sync.
Contact details: search for 084 022 9779, 27840229779 and stefantechtips@gmail.com and replace them.
Colours: change the brand and navy values in the tailwind.config block.
Hours and location: edit the "Drop-off location and hours" card.
Known limitations
Bookings are not sent anywhere. The form saves to the visitor's own browser localStorage. The owner does not receive it, and the owner dashboard only shows bookings made in that same browser. To receive real bookings, connect the form to a backend or form service (for example Netlify Forms, Formspree, or an email/WhatsApp API).
The admin login is not secure. Credentials are checked in client-side JavaScript, so anyone can read them from the page source or this repository. Treat it as a convenience view only, never as real protection. Do not rely on it for private data.
CDN dependencies. Tailwind's Play CDN is intended for prototyping. For production, consider building Tailwind with its CLI to reduce page weight.
Favicon. The page references /favicon.png, which must exist in the repo root.
