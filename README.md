# Alzheimers-together
import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useState, type ReactNode } from "react";
import { format, parseISO } from "date-fns";
import {
  Heart,
  ShieldCheck,
  Sun,
  Moon,
  CalendarDays,
  ChartNoAxesCombined,
  HandHeart,
  CircleAlert,
  Check,
  LockKeyhole,
  ChevronDown,
  Download,
  Copy,
  FileText,
  Phone,
  Mail,
  Trash2,
  ArrowRight,
  Leaf,
  Utensils,
  BedDouble,
  MessageCircle,
  Music,
  NotebookPen,
} from "lucide-react";
import { Button } from "@/components/ui/button";
import { Calendar } from "@/components/ui/calendar";
import { Popover, PopoverContent, PopoverTrigger } from "@/components/ui/popover";
import { TrackerChart } from "@/components/tracker-chart";
import illustration from "@/assets/together-illustration.asset.json";
import {
  STORAGE_KEY,
  MEDICAL_ADVICE,
  CARER_MESSAGE,
  choices,
  noticedOptions,
  helpedOptions,
  emptyStore,
  blankEntry,
  dayKey,
  readableDate,
  parseStore,
  hasAnswers,
  saveEntry,
  inPeriod,
  needsCarerSupport,
  makeExamples,
  counts,
  topItems,
  answerLabel,
  summaryText,
  makeCSV,
  type Entry,
  type Store,
  type AnswerKey,
} from "@/lib/tracker";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Alzheimer’s Together tracker | Daily check-ins for carers" },
      {
        name: "description",
        content:
          "A kind, private daily tracker for families and carers in the UK. Notice patterns, look after yourself and prepare a summary for your GP.",
      },
      {
        property: "og:title",
        content: "Alzheimer’s Together tracker | Daily check-ins for carers",
      },
      {
        property: "og:description",
        content:
          "Record their day and your wellbeing. Your check-ins stay on your device, with private reports for GP appointments.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Tracker,
});
type Tab = "today" | "patterns" | "support";
function Panel({
  children,
  support = false,
  title,
}: {
  children: ReactNode;
  support?: boolean;
  title?: string;
}) {
  return (
    <aside className={`alert-panel ${support ? "support-panel" : ""}`}>
      <span>{support ? <HandHeart size={23} /> : <CircleAlert size={23} />}</span>
      <div>
        {title && <h3>{title}</h3>}
        {children}
      </div>
    </aside>
  );
}
function ChoiceQuestion({
  title,
  hint,
  field,
  entry,
  change,
  tone,
  icon,
}: {
  title: string;
  hint?: string;
  field: AnswerKey;
  entry: Entry;
  change: (entry: Entry) => void;
  tone?: string;
  icon?: ReactNode;
}) {
  return (
    <section className={`question-card ${tone ? `tone-${tone}` : ""}`}>
      <fieldset>
        <legend>
          <span className="inline-flex items-center gap-2">
            {icon}
            {title}
          </span>
        </legend>
        {hint ? <p className="hint">{hint}</p> : <div className="mb-4 clear-both" />}
        <div className="choice-grid">
          {choices[field].map((label, index) => (
            <label key={label} className="choice-label">
              <input
                type="radio"
                name={field}
                checked={entry[field] === index}
                onChange={() => change({ ...entry, [field]: index })}
              />
              <span>{label}</span>
            </label>
          ))}
        </div>
        {entry[field] !== null && (
          <Button
            type="button"
            variant="link"
            size="sm"
            className="mt-1 px-0"
            onClick={() => change({ ...entry, [field]: null })}
          >
            Clear answer
          </Button>
        )}
      </fieldset>
    </section>
  );
}
function MultiQuestion({
  title,
  hint,
  field,
  entry,
  change,
  icon,
}: {
  title: string;
  hint: string;
  field: "noticed" | "helped";
  entry: Entry;
  change: (entry: Entry) => void;
  icon: ReactNode;
}) {
  const options = field === "noticed" ? noticedOptions : helpedOptions;
  return (
    <section className="question-card full-width">
      <fieldset>
        <legend>
          <span className="inline-flex items-center gap-2">
            {icon}
            {title}
          </span>
        </legend>
        <p className="hint">{hint}</p>
        <div className="choice-grid">
          {options.map((label) => (
            <label key={label} className="choice-label">
              <input
                type="checkbox"
                checked={entry[field].includes(label)}
                onChange={(event) =>
                  change({
                    ...entry,
                    [field]: event.target.checked
                      ? [...entry[field], label]
                      : entry[field].filter((value) => value !== label),
                  })
                }
              />
              <span>{label}</span>
            </label>
          ))}
        </div>
      </fieldset>
    </section>
  );
}
function Segmented({
  name,
  values,
  value,
  change,
}: {
  name: string;
  values: number[];
  value: number;
  change: (value: number) => void;
}) {
  return (
    <div className="segmented" role="group" aria-label={name}>
      {values.map((days) => (
        <label key={days}>
          <input
            type="radio"
            name={name}
            value={days}
            checked={value === days}
            onChange={() => change(days)}
          />
          Last {days} days
        </label>
      ))}
    </div>
  );
}
function Tracker() {
  const [store, setStore] = useState<Store>(emptyStore);
  const [ready, setReady] = useState(false);
  const [today, setToday] = useState<Date | null>(null);
  const [entry, setEntry] = useState<Entry>(blankEntry(""));
  const [tab, setTab] = useState<Tab>("today");
  const [warning, setWarning] = useState("");
  const [status, setStatus] = useState("");
  const [dateOpen, setDateOpen] = useState(false);
  const [period, setPeriod] = useState(7);
  const [removeDate, setRemoveDate] = useState("");
  const [deleteAll, setDeleteAll] = useState(false);
  useEffect(() => {
    const now = new Date();
    setToday(now);
    let loaded = emptyStore;
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) loaded = parseStore(raw);
    } catch {
      setWarning(
        "Your saved check-ins could not be opened. Storage may be blocked. New check-ins may not stay on this device.",
      );
    }
    setStore(loaded);
    setEntry(loaded.entries.find((item) => item.date === dayKey(now)) ?? blankEntry(dayKey(now)));
    setReady(true);
    document.documentElement.classList.toggle("dark", loaded.theme === "dark");
    const sync = () => {
      const hash = window.location.hash.slice(1);
      setTab(hash === "patterns" || hash === "support" ? hash : "today");
      setStatus("");
      setDeleteAll(false);
      setRemoveDate("");
    };
    sync();
    window.addEventListener("hashchange", sync);
    return () => window.removeEventListener("hashchange", sync);
  }, []);
  function persist(next: Store) {
    setStore(next);
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(next));
      setWarning("");
      return true;
    } catch {
      setWarning(
        "Storage is blocked or full. Your check-ins are available while this page is open, but may be lost when you leave. You can download a report to keep them.",
      );
      return false;
    }
  }
  function chooseDate(date: Date | undefined) {
    if (!date || !today || dayKey(date) > dayKey(today)) return;
    const key = dayKey(date);
    setEntry(store.entries.find((item) => item.date === key) ?? blankEntry(key));
    setStatus("");
    setDateOpen(false);
  }
  function changeEntry(next: Entry) {
    setEntry(next);
    setStatus("");
  }
  function submit(event: React.FormEvent) {
    event.preventDefault();
    if (!hasAnswers(entry)) {
      setStatus("Choose at least one answer, then save.");
      return;
    }
    const saved = persist(saveEntry(store, entry));
    setStatus(
      saved
        ? `Check-in saved for ${readableDate(entry.date)}. You can come back and update it.`
        : "Check-in kept for this visit only. See the storage warning above.",
    );
  }
  function clearAll() {
    if (!deleteAll) {
      setDeleteAll(true);
      return;
    }
    persist({ ...emptyStore, theme: store.theme });
    if (today) setEntry(blankEntry(dayKey(today)));
    setDeleteAll(false);
    setStatus("All check-ins and the saved name have been deleted.");
  }
  const support = today ? needsCarerSupport(store.example ? [] : store.entries, today) : false;
  const existing = store.entries.some((item) => item.date === entry.date);
  const shown = today ? inPeriod(store.entries, period, today) : [];
  const sudden = shown.filter((item) => item.sudden);
  const title =
    tab === "today"
      ? "One day at a time."
      : tab === "patterns"
        ? "A little perspective."
        : "You’re not on your own.";
  const subtitle =
    tab === "today"
      ? "A few small observations can help you see the bigger picture. Take a moment for their day, and for yours."
      : tab === "patterns"
        ? "Your everyday observations, brought together. Something useful to take to your next appointment."
        : "Help for them. Support for you. There’s someone to turn to when you need a hand.";
  return (
    <div>
      <header className="app-header">
        <div className="header-inner">
          <div className="brand-row">
            <div className="brand">
              <Heart className="brand-mark" strokeWidth={1.6} />
              <div>
                <div className="brand-name">
                  Alzheimer’s Together <span className="block sm:inline font-normal">tracker</span>
                </div>
                <div className="brand-subtitle">For families and carers</div>
              </div>
            </div>
            <div className="header-tools">
              <span className="private-label">
                <ShieldCheck size={17} />
                Private to this device
              </span>
              <Button
                variant="ghost"
                size="icon"
                aria-label={store.theme === "dark" ? "Use light mode" : "Use dark mode"}
                title={store.theme === "dark" ? "Use light mode" : "Use dark mode"}
                onClick={() => {
                  const theme = store.theme === "dark" ? "light" : "dark";
                  persist({ ...store, theme });
                  document.documentElement.classList.toggle("dark", theme === "dark");
                }}
              >
                {store.theme === "dark" ? <Sun /> : <Moon />}
              </Button>
            </div>
          </div>
          <div className="intro">
            <div>
              <h1>{title}</h1>
              <p>{subtitle}</p>
            </div>
            <img
              src={illustration.url}
              alt="A family carer and an older woman sharing a quiet cup of tea"
            />
          </div>
          <nav className="tab-nav" aria-label="Tracker screens">
            {(
              [
                { id: "today", label: "Today", icon: CalendarDays },
                { id: "patterns", label: "Patterns", icon: ChartNoAxesCombined },
                { id: "support", label: "Support", icon: HandHeart },
              ] as const
            ).map((item) => (
              <a
                key={item.id}
                className="tab-link"
                href={`#${item.id}`}
                aria-current={tab === item.id ? "page" : undefined}
              >
                <item.icon size={20} />
                {item.label}
              </a>
            ))}
          </nav>
        </div>
      </header>
      <main className="main">
        {warning && (
          <p className="warning" role="alert">
            {warning}
          </p>
        )}
        {!ready || !today ? (
          <p role="status">Opening your tracker…</p>
        ) : (
          <>
            {store.example && (
              <div className="example-banner">
                <span>You are looking at example data, not real check-ins.</span>
                <Button
                  size="sm"
                  variant="outline"
                  onClick={() => {
                    persist({ ...store, entries: [], example: false });
                    setEntry(blankEntry(entry.date));
                    setStatus("Example data removed.");
                  }}
                >
                  Remove example data
                </Button>
              </div>
            )}
            {tab === "today" && (
              <form onSubmit={submit}>
                <div className="screen-heading">
                  <div>
                    <h2>Your daily check-in</h2>
                    <p>Every question is optional. Just answer what you can.</p>
                  </div>
                  <Popover open={dateOpen} onOpenChange={setDateOpen}>
                    <PopoverTrigger asChild>
                      <Button variant="outline" className="date-button">
                        <CalendarDays />
                        {format(parseISO(entry.date), "d MMMM yyyy")}
                        <ChevronDown size={16} />
                      </Button>
                    </PopoverTrigger>
                    <PopoverContent className="w-auto p-0" align="end">
                      <Calendar
                        mode="single"
                        selected={parseISO(entry.date)}
                        onSelect={chooseDate}
                        disabled={{ after: today }}
                        endMonth={today}
                        className="pointer-events-auto [--cell-size:2.75rem]"
                      />
                    </PopoverContent>
                  </Popover>
                </div>
                <Panel>
                  <label className="sudden-label">
                    <input
                      type="checkbox"
                      checked={entry.sudden}
                      onChange={(event) => changeEntry({ ...entry, sudden: event.target.checked })}
                    />
                    Sudden confusion or a sharp change in behaviour
                  </label>
                  {entry.sudden ? (
                    <p role="alert">{MEDICAL_ADVICE}</p>
                  ) : (
                    <p>If something feels suddenly different, tick this first.</p>
                  )}
                </Panel>
                <div className="question-grid">
                  <ChoiceQuestion
                    title="How confused were they today?"
                    hint="Compared with a usual day for them."
                    field="confusion"
                    tone="confusion"
                    entry={entry}
                    change={changeEntry}
                  />
                  <ChoiceQuestion
                    title="How was their mood?"
                    hint="Think about how they seemed overall."
                    field="mood"
                    tone="mood"
                    entry={entry}
                    change={changeEntry}
                  />
                  <ChoiceQuestion
                    title="How did they sleep last night?"
                    field="sleep"
                    entry={entry}
                    change={changeEntry}
                    icon={<BedDouble size={20} />}
                  />
                  <ChoiceQuestion
                    title="Eating and drinking"
                    field="eating"
                    entry={entry}
                    change={changeEntry}
                    icon={<Utensils size={20} />}
                  />
                  <MultiQuestion
                    title="Did you notice any of these?"
                    hint="Choose any that you noticed today."
                    field="noticed"
                    entry={entry}
                    change={changeEntry}
                    icon={<MessageCircle size={20} />}
                  />
                  <MultiQuestion
                    title="What helped today?"
                    hint="Little things count. Choose any that helped."
                    field="helped"
                    entry={entry}
                    change={changeEntry}
                    icon={<Music size={20} />}
                  />
                  <section className="question-card full-width">
                    <div className="note-header">
                      <h3>
                        <label htmlFor="daily-note" className="inline-flex gap-2 items-center">
                          <NotebookPen size={20} />
                          Anything else to remember?
                        </label>
                      </h3>
                      <span className="optional">Optional</span>
                    </div>
                    <p className="hint">
                      A small detail you might want to mention at an appointment.
                    </p>
                    <textarea
                      id="daily-note"
                      className="note-input"
                      placeholder="What stood out today?"
                      maxLength={400}
                      value={entry.note}
                      onChange={(event) => changeEntry({ ...entry, note: event.target.value })}
                    />
                    <p className="char-count">{entry.note.length} / 400</p>
                  </section>
                  <div className="full-width">
                    <ChoiceQuestion
                      title="And how are you doing today?"
                      hint="This is just for you. It stays on this device."
                      field="carer"
                      tone="carer"
                      entry={entry}
                      change={changeEntry}
                    />
                  </div>
                </div>
                {support && (
                  <div className="section-gap">
                    <Panel support>
                      <p>{CARER_MESSAGE}</p>
                      <a href="#support">
                        Find support <ArrowRight className="inline" size={17} />
                      </a>
                    </Panel>
                  </div>
                )}
                <div className="save-row">
                  <span className="privacy-note">
                    <LockKeyhole size={17} />
                    Only saved in this browser, on this device.
                  </span>
                  <Button size="lg" type="submit">
                    <Check />
                    {existing && !store.example ? "Update check-in" : "Save check-in"}
                  </Button>
                </div>
                <p className="status" role="status">
                  {status}
                </p>
              </form>
            )}
            {tab === "patterns" && (
              <>
                <div className="screen-heading">
                  <div>
                    <h2>Your patterns</h2>
                    <p>
                      {store.entries.length >= 2
                        ? `You logged ${shown.length} of the last ${period} days.`
                        : "Small observations, over time."}
                    </p>
                  </div>
                  {store.entries.length >= 2 && (
                    <Segmented
                      name="Chart period"
                      values={[7, 14]}
                      value={period}
                      change={setPeriod}
                    />
                  )}
                </div>
                {store.entries.length < 2 ? (
                  <section className="empty-state">
                    <ChartNoAxesCombined />
                    <h3>A picture takes a little time</h3>
                    <p>
                      Save a check-in on the Today tab. Once you have two or more, patterns will
                      appear here.
                    </p>
                    <Button asChild variant="outline">
                      <a href="#today">
                        <CalendarDays />
                        Go to Today
                      </a>
                    </Button>
                    {store.entries.length === 0 && (
                      <div className="mt-4">
                        <Button
                          variant="link"
                          onClick={() => {
                            const examples = makeExamples(today);
                            persist({ ...store, entries: examples, example: true });
                            setEntry(
                              examples.find((item) => item.date === entry.date) ??
                                blankEntry(entry.date),
                            );
                          }}
                        >
                          Load example data
                        </Button>
                      </div>
                    )}
                  </section>
                ) : (
                  <>
                    {sudden.length > 0 && (
                      <Panel title="Sudden changes you noted">
                        <p>{sudden.map((item) => readableDate(item.date)).join(", ")}</p>
                        <p>{MEDICAL_ADVICE}</p>
                      </Panel>
                    )}
                    <div className="question-grid">
                      <div className="full-width">
                        <TrackerChart
                          entries={shown}
                          days={period}
                          today={today}
                          field="confusion"
                          title="Confusion"
                          tone="confusion"
                        />
                      </div>
                      <TrackerChart
                        entries={shown}
                        days={period}
                        today={today}
                        field="mood"
                        title="Mood"
                        tone="mood"
                      />
                      <TrackerChart
                        entries={shown}
                        days={period}
                        today={today}
                        field="carer"
                        title="How you are doing"
                        tone="carer"
                      />
                      <section className="question-card full-width">
                        <h3 className="inline-flex items-center gap-2">
                          <BedDouble size={20} />
                          Sleep and eating
                        </h3>
                        <div className="question-grid mt-4">
                          <div>
                            <strong>Sleep last night</strong>
                            {counts(shown, "sleep").map((item) => (
                              <div className="stat-label text-base mt-2" key={item.label}>
                                <span>{item.label}</span>
                                <span>{item.count} days</span>
                              </div>
                            ))}
                          </div>
                          <div>
                            <strong>Eating and drinking</strong>
                            {counts(shown, "eating").map((item) => (
                              <div className="stat-label text-base mt-2" key={item.label}>
                                <span>{item.label}</span>
                                <span>{item.count} days</span>
                              </div>
                            ))}
                          </div>
                        </div>
                      </section>
                      <Frequency entries={shown} field="noticed" title="What you noticed" />
                      <Frequency entries={shown} field="helped" title="What helped" />
                    </div>
                  </>
                )}
                <div className="section-gap">
                  <ExportCard store={store} today={today} update={persist} />
                </div>
                <details className="section-gap">
                  <summary>All check-ins ({store.entries.length})</summary>
                  {[...store.entries].reverse().map((item) => (
                    <article className="log-entry" key={item.date}>
                      <div className="log-entry-header">
                        <strong>{readableDate(item.date)}</strong>
                        <Button
                          variant="ghost"
                          size="sm"
                          onClick={() => {
                            if (removeDate !== item.date) {
                              setRemoveDate(item.date);
                              return;
                            }
                            const next = {
                              ...store,
                              entries: store.entries.filter((e) => e.date !== item.date),
                            };
                            persist(next);
                            if (entry.date === item.date) setEntry(blankEntry(item.date));
                            setRemoveDate("");
                            setStatus(`Check-in removed for ${readableDate(item.date)}.`);
                          }}
                        >
                          <Trash2 />
                          {removeDate === item.date ? "Tap again to confirm" : "Remove"}
                        </Button>
                      </div>
                      {item.sudden && <p className="warning">Sudden change flagged</p>}
                      <p>
                        Confusion: {answerLabel(item, "confusion")}. Mood:{" "}
                        {answerLabel(item, "mood")}.
                      </p>
                      <p>
                        Sleep: {answerLabel(item, "sleep")}. Eating: {answerLabel(item, "eating")}.
                      </p>
                      <p>How you were doing: {answerLabel(item, "carer")}</p>
                      {item.noticed.length > 0 && <p>Noticed: {item.noticed.join("; ")}</p>}
                      {item.helped.length > 0 && <p>Helped: {item.helped.join("; ")}</p>}
                      {item.note && <p>{item.note}</p>}
                    </article>
                  ))}
                </details>
                <p className="status" role="status">
                  {status}
                </p>
              </>
            )}
            {tab === "support" && (
              <>
                <div className="screen-heading">
                  <div>
                    <h2>A little support</h2>
                    <p>You don’t have to manage everything alone.</p>
                  </div>
                </div>
                <Panel title="When to get medical help">
                  <p>{MEDICAL_ADVICE}</p>
                </Panel>
                {support && (
                  <Panel support title="Your wellbeing matters">
                    <p>{CARER_MESSAGE}</p>
                  </Panel>
                )}
                <div className="question-grid">
                  <section className="question-card">
                    <h3 className="inline-flex items-center gap-2">
                      <Phone size={21} />
                      Someone to talk to
                    </h3>
                    <div className="helpline">
                      <h4>Dementia UK helpline</h4>
                      <a href="tel:08008886678">
                        <Phone size={19} />
                        0800 888 6678
                      </a>
                      <a className="email" href="mailto:helpline@dementiauk.org">
                        <Mail size={18} />
                        helpline@dementiauk.org
                      </a>
                      <p>
                        9am to 9pm Monday to Friday
                        <br />
                        9am to 5pm Saturday and Sunday
                      </p>
                    </div>
                    <div className="helpline">
                      <h4>Carers UK helpline</h4>
                      <a href="tel:08088087777">
                        <Phone size={19} />
                        0808 808 7777
                      </a>
                      <p>9am to 6pm Monday to Friday</p>
                    </div>
                  </section>
                  <section className="question-card support-panel">
                    <h3 className="inline-flex items-center gap-2">
                      <Leaf size={21} />
                      Looking after yourself
                    </h3>
                    <p>Your health matters as much as theirs.</p>
                    <ul className="support-list">
                      <li>
                        <strong>Seek support.</strong> Ask your council for a carer’s assessment.
                      </li>
                      <li>
                        <strong>Share your experiences.</strong> Carer groups and helplines can be a
                        listening ear.
                      </li>
                      <li>
                        <strong>Take a break.</strong> Ask about respite care.
                      </li>
                      <li>
                        <strong>Keep in touch</strong> with friends and family.
                      </li>
                      <li>
                        <strong>Plan ahead.</strong> Consider a Lasting Power of Attorney while they
                        can still make decisions.
                      </li>
                    </ul>
                    <p>
                      If their behaviour worries you, speak to the GP or care team rather than
                      coping alone.
                    </p>
                  </section>
                  <section className="question-card full-width blue-panel">
                    <h3 className="inline-flex items-center gap-2">
                      <ShieldCheck size={21} />
                      About this tracker
                    </h3>
                    <p>
                      Your check-ins stay in this browser on this device. Nothing is sent anywhere
                      unless you choose to download, copy or share a report.
                    </p>
                    <p>
                      This tracker does not diagnose Alzheimer’s disease or work out a stage. It is
                      not medical advice; speak to a doctor, pharmacist or nurse.
                    </p>
                    <p className="hint">
                      Deleting check-ins also deletes the saved name. This cannot be undone.
                    </p>
                    <Button variant="outline" onClick={clearAll}>
                      <Trash2 />
                      {deleteAll ? "Tap again to confirm" : "Delete all check-ins"}
                    </Button>
                    {deleteAll && (
                      <Button variant="ghost" onClick={() => setDeleteAll(false)}>
                        Cancel
                      </Button>
                    )}
                  </section>
                </div>
                <p className="status" role="status">
                  {status}
                </p>
              </>
            )}
          </>
        )}
      </main>
      <footer className="footer">
        <p>
          <Heart size={15} />
          Part of the Alzheimer’s Together guide for families and carers.
        </p>
      </footer>
    </div>
  );
}
function Frequency({
  entries,
  field,
  title,
}: {
  entries: Entry[];
  field: "noticed" | "helped";
  title: string;
}) {
  const items = topItems(entries, field).slice(0, 5);
  return (
    <section className="question-card">
      <h3>{title}</h3>
      {items.length ? (
        <ul className="stat-list">
          {items.map((item) => (
            <li key={item.label}>
              <div className="stat-label">
                <span>{item.label}</span>
                <span>
                  {item.count} of {entries.length} days
                </span>
              </div>
              <progress
                value={item.count}
                max={Math.max(1, entries.length)}
                aria-label={`${item.label}: ${item.count} of ${entries.length} days`}
              />
            </li>
          ))}
        </ul>
      ) : (
        <p className="hint mt-3">No answers recorded in this period.</p>
      )}
    </section>
  );
}
function ExportCard({
  store,
  today,
  update,
}: {
  store: Store;
  today: Date;
  update: (store: Store) => boolean;
}) {
  const [days, setDays] = useState(14);
  const [includeNotes, setIncludeNotes] = useState(true);
  const [includeCarer, setIncludeCarer] = useState(false);
  const [status, setStatus] = useState("");
  const [fallback, setFallback] = useState(false);
  const options = { days, includeNotes, includeCarer, today };
  const text = summaryText(store, options);
  const hasEntries = inPeriod(store.entries, days, today).length > 0;
  async function action(kind: "pdf" | "csv" | "copy") {
    if (!hasEntries) {
      setStatus("There are no check-ins in this period. Choose a longer one.");
      return;
    }
    setStatus("");
    setFallback(false);
    try {
      if (kind === "copy") {
        try {
          await navigator.clipboard.writeText(text);
          setStatus("Summary copied. You can paste it wherever you choose.");
        } catch {
          setFallback(true);
          setStatus("Copying is blocked. Select the summary below and copy it yourself.");
        }
      } else {
        const reports = await import("@/lib/reports");
        if (kind === "pdf") {
          reports.downloadPDF(store, options);
          setStatus("PDF report prepared and sent to your browser’s downloads.");
        } else {
          reports.downloadFile(
            makeCSV(store, options),
            "text/csv;charset=utf-8",
            "alzheimers-together-data.csv",
          );
          setStatus("CSV data prepared and sent to your browser’s downloads.");
        }
      }
    } catch {
      setStatus("The file could not be prepared. Please try again, or copy the summary instead.");
    }
  }
  return (
    <section className="question-card">
      <div className="export-heading">
        <FileText size={23} />
        <h3>Share with your doctor</h3>
      </div>
      <p className="hint">
        Make a report from your check-ins to bring to an appointment. It is built on this device. It
        only leaves it if you save, copy or send it yourself.
      </p>
      <div className="export-form">
        <div>
          <label htmlFor="person-name" className="field-label">
            Name of the person <span className="optional">(optional)</span>
          </label>
          <input
            id="person-name"
            className="name-input"
            maxLength={80}
            value={store.name}
            onChange={(event) => update({ ...store, name: event.target.value })}
            placeholder="Their name"
            autoComplete="off"
          />
        </div>
        <div>
          <span className="field-label">Report period</span>
          <Segmented
            name="Report period"
            values={[7, 14, 30]}
            value={days}
            change={(value) => {
              setDays(value);
              setStatus("");
            }}
          />
        </div>
      </div>
      <fieldset className="export-include">
        <legend className="field-label">Include</legend>
        <label>
          <input
            type="checkbox"
            checked={includeNotes}
            onChange={(event) => {
              setIncludeNotes(event.target.checked);
              setStatus("");
            }}
          />
          My notes
        </label>
        <label>
          <input
            type="checkbox"
            checked={includeCarer}
            onChange={(event) => {
              setIncludeCarer(event.target.checked);
              setStatus("");
            }}
          />
          How I am doing
        </label>
        <p className="hint">Your own wellbeing answers are left out unless you tick this.</p>
      </fieldset>
      {!hasEntries && (
        <p className="warning">There are no check-ins in this period. Choose a longer one.</p>
      )}
      <div className="export-actions">
        <Button disabled={!hasEntries} onClick={() => void action("pdf")}>
          <Download />
          Download PDF report
        </Button>
        <Button variant="outline" disabled={!hasEntries} onClick={() => void action("csv")}>
          <Download />
          Download data (CSV)
        </Button>
        <Button variant="outline" disabled={!hasEntries} onClick={() => void action("copy")}>
          <Copy />
          Copy summary
        </Button>
      </div>
      <p className="status" role="status">
        {status}
      </p>
      {fallback ? (
        <div className="mt-4">
          <label htmlFor="copy-fallback" className="field-label">
            Summary to copy
          </label>
          <textarea
            id="copy-fallback"
            className="note-input"
            readOnly
            value={text}
            rows={12}
            onFocus={(event) => event.target.select()}
          />
        </div>
      ) : (
        <details className="mt-3">
          <summary>Preview the summary text</summary>
          <pre className="summary-preview">{text}</pre>
        </details>
      )}
    </section>
  );
}
