## Core principles

The JustFix.nyc Tenant Platform (sometimes called "tenants2")
was designed with the following principles:

* **Progressive enhancement**. JustFix services are used by
  tenants in a wide variety of devices and contexts that are
  difficult to predict. For example, many low-income individuals
  may need to use our services on computers with ancient
  browsers in housing court, or they may use older cell
  phones with outdated browsers.
  
  Due to this, we strive to build the platform in such a way
  that a baseline experience works on virtually any browser,
  and may optionally become progressively enhanced to harness
  the capabilities of the user's device and network connection.

* **Seamlessness**. End-users should not experience layout
  instability or "jank" when using the site. For example,
  the initial page load should not result in different
  pieces of content popping in or out of view, potentially
  derailing a user's train of thought and causing anxiety.

* **Accessibility**. The platform should be usable by
  anyone, regardless of any visual, motor, or cognitive
  impairments.

  This means, for example, that the site needs to be fully
  usable via the keyboard, screen readers, or other
  assistive technologies (ATs).

* **Stability**. A suite of unit and integration help
  ensure that nothing accidentally breaks when we change
  things.

  Furthermore, wherever possible, we use tools
  like [TypeScript][] and [mypy][] to ensure that the site
  doesn't accidentally crash. These tools also allow us
  to more easily understand and refactor the codebase.

* **Resiliency**. The platform is designed to work when
  third-party services may be down or unavailable. As a
  corollary, whenever possible, integration with third-party
  services should be optional, rather than required.

* **Security**. The platform should be resistant to
  malicious attacks through the use of best practices
  such as [Content Security Policy][CSP]. Sensitive
  data should be protected by two-factor authentication,
  and other measures should be taken to ensure that
  users and their data are safe.

[TypeScript]: https://www.typescriptlang.org/
[mypy]: http://mypy-lang.org/
[CSP]: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

## A concrete example

To illustrate some of the core principles in action, we can examine
the address field used by the platform.

If the user’s JavaScript and the
[NYC Planning Labs GeoSearch API][geosearch] are working, we present
the user with a progressively-enhanced auto-complete experience that
is made accessible to screen-readers via the excellent [Downshift][]
component:

> <img src="images/address-autocomplete.png">

However, if either one of these prerequisites isn’t met--or if a network
error occurs while the user is using the widget--the user sees the
baseline user interface, which involves a non-autocompleting address
field and an additional set of radio buttons asking for the user’s
borough:

> <img src="images/address-baseline.png">

Additionally, because geocoding needs to be done after the user submits
the form, if the geocoded address is significantly different from the
one the user entered, a modal is shown that allows the user to confirm
that the geocoded address is correct.

[geosearch]: https://geosearch.planninglabs.nyc/
[Downshift]: https://github.com/downshift-js/downshift

## Architectural overview

<img src="images/architecture.svg" alt="The browser communicates with a Django server via HTTP GET/POST in the baseline state and GraphQL when progressively-enhanced. The Django server communicates with a JSX rendering service and a Postgres database.">

The architecture consists of the following parts:

* The user's **browser** only needs to be capable of rendering HTML and
  submitting forms via standard HTTP GET and POST. This is the
  peanut from Aaron Gustafson's
  [M&M metaphor for progressive enhancement][tasty].

  If CSS is available and has been delivered to the browser
  successfully, the page's content and core functionality is
  embellished with visual styling--the chocolate slathered on the
  peanut, as Gustafson would say.

  Finally, if JavaScript is [available][sil_jsavail] and
  has been [delivered][govuk_jsavail] to the browser successfully,
  the experience is further enhanced with
  additional interactivity. Some fields are embellished
  with autocomplete functionality; forms are submitted asynchronously
  via GraphQL, and page transitions make it easier for users to have a
  mental model of their experience. In Gustafson's metaphor, this is the
  sugary candy shell our confection is encased in.

  In technical terms, the platform behaves as a standard
  "Web 1.0"-style application by default, but transforms
  into a single-page application (SPA) if the browser has
  the capabilities. A notable exception is if the user is
  having technical issues with the site, in which case
  they may opt-in to [compatibility mode][], which forces
  the app back into "Web 1.0" behavior.

* The **Django server** responds to all requests from the user's
  browser. We use a wide variety of Django's features, relying
  heavily on its model and form validation frameworks, as well
  as its administrative user interface.

* The **JSX rendering service**, sometimes called "lambda", is
  responsible for rendering the user's intial page content (this
  mechanism is sometimes referred to as "server-side rendering", or SSR).
  This helps ensure that the user's experience is seamless,
  and also makes it possible for the site to work without JavaScript
  on the client-side.

  At present, this service is spawned as a subprocess by the Django
  server, rather than being a separate server accessed over the
  network (though it may migrate to the latter someday).

* The **Postgres database** stores all user data.

  Note that it is independent from an optional, secondary database
  containing open data about NYC ([NYCDB][]), which the platform
  uses to gain insight about the user's housing situation (such as who
  the user's landlord is, given their address).

[compatibility mode]: https://github.com/JustFixNYC/tenants2/pull/193
[sil_jsavail]: https://kryogenix.org/code/browser/everyonehasjs.html
[govuk_jsavail]: https://gds.blog.gov.uk/2013/10/21/how-many-people-are-missing-out-on-javascript-enhancement/
[NYCDB]: https://github.com/nycdb/nycdb
[tasty]: https://adaptivewebdesign.info/1st-edition/read/chapter-1.html#tasty-at-any-level
