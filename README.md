# Web Scraping With Ruby

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=Ruby&color=brightgreen" />](https://github.com/topics/ruby) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping)

- [What is web scraping with Ruby?](#what-is-web-scraping-with-ruby)
- [Installing Ruby](#installing-ruby)
- [Scraping static pages](#scraping-static-pages)
- [Scraping dynamic pages](#scraping-dynamic-pages)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

Ruby is a time-tested, open-source programming language. Its first version was released in 1996, while the latest major iteration 3 was dropped in 2020. This article covers tools and techniques for web scraping with Ruby that work with the latest version 3.

We’ll begin with a step-by-step overview of scraping static public web pages first and shift our focus to the means of scraping dynamic pages. While the first approach works with most websites, it will not function with the dynamic pages that use JavaScript to render the content. To handle these sites, we’ll look at headless browsers.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/web-scraping-with-ruby?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877).

## What is web scraping with Ruby?

Web scraping with Ruby means fetching public web pages from a Ruby program and turning their HTML
into data you can use. The language has had the pieces for a long time: HTTParty for the requests,
Nokogiri for the parsing, and Selenium WebDriver for the pages that only exist once JavaScript has
run.

Which of those you need depends on the target. A server-rendered page can be fetched and parsed in
a handful of lines — no browser involved — and that covers most of the web. A page that builds
itself in the browser returns almost nothing to an HTTP client, and needs a real browser or a
service that renders on your behalf. This guide takes both routes in turn, finishing with
pagination and a CSV export.

## Installing Ruby

To install Ruby on **Windows**, run the following:

```batch
choco install ruby
```

To install Ruby on **macOS**, use a package manager such as [Homebrew](https://brew.sh/). Enter the following in the terminal:

```shell
brew install ruby
```

For **Linux**, use the package manager for your distro. For example, run the following for Ubuntu:

```shell
sudo apt install ruby-full
```

## Scraping static pages

In this section, we’ll write a web scraper that can scrape data from [https://sandbox.oxylabs.io/products])(https://sandbox.oxylabs.io/products) . It is a dummy video game store for practicing web scraping with static websites.

### Installing required gems

```shell
gem install httparty
gem install nokogiri
gem install csv
```

### Making an HTTP request

```ruby
require 'httparty'
response = HTTParty.get('https://sandbox.oxylabs.io/products')
if response.code == 200
    puts response.body
else
    puts "Error: #{response.code}"
    exit
end
```

### Parsing HTML with Nokogiri

```ruby
require 'nokogiri'
document = Nokogiri::HTML4(response.body)
```

```ruby
games = []
50.times do |i|
  url = "https://sandbox.oxylabs.io/products?page={i+1}"
  response = HTTParty.get(url)
  document = Nokogiri::HTML(response.body)
  all_game_containers = document.css('.product-card')

  all_game_containers.each do |container|
    title = container.css('h4').text.strip
    price = container.css('.price-wrapper').text.delete('^0-9.')
    category_elements = container.css('.category span')
    categories = category_elements.map { |elem| elem.text.strip }.join(', ')
    game = [title, price, categories]
  end
end

```

### Writing scraped data to a CSV file

```ruby
require 'csv'
CSV.open(
  'games.csv',
  'w+',
  write_headers: true,
  headers: %w[Title, Price, Categories]
) do |csv|
  50.times do |i|
    response = HTTParty.get("https://sandbox.oxylabs.io/products?page={i+1}")
    document = Nokogiri::HTML4(response.body)
    all_game_containers = document.css('.product-card')
    all_games_containers.each do |container|
      title = container.css('h4').text.strip
      price = container.css('.price-wrapper').text.delete('^0-9.')
      category_elements = container.css('.category span')
      categories = category_elements.map { |elem| elem.text.strip }.join(', ')    
      game = [title, price, categories]
      csv << game
    end
  end
end

```

## Scraping dynamic pages

### Required installation

```shell
gem install selenium-webdriver
gem install csv
```

### Loading a dynamic website

```ruby
require 'selenium-webdriver'

driver = Selenium::WebDriver.for(:chrome)
```

### Locating HTML elements via CSS selectors

```ruby
document = Nokogiri::HTML(driver.page_source)
```

```ruby
quotes = []
quote_elements = driver.find_elements(css: '.quote')
quote_elements.each do |quote_el|
  quote_text = quote_el.find_element(css: '.text').attribute('textContent')
  author = quote_el.find_element(css: '.author').attribute('textContent')
  quotes << [quote_text, author]
end
```

### Handling pagination

```ruby
quotes = []
while true do
  quote_elements = driver.find_elements(css: '.quote')
  quote_elements.each do |quote_el|
    quote_text = quote_el.find_element(css: '.text').attribute('textContent')
    author = quote_el.find_element(css: '.author').attribute('textContent')
    quotes << [quote_text, author]
  end
  begin
    driver.find_element(css: '.next >a').click
  rescue
    break # Next button not found
  end
end
```

### Creating a CSV file

```ruby
require 'csv'

CSV.open('quotes.csv', 'w+', write_headers: true,
         headers: %w[Quote Author]) do |csv|
  quotes.each do |quote|
    csv << quote
  end
end
```

If you wish to find out more about web scraping with Ruby, see our [blog post](https://oxylabs.io/blog/web-scraping-with-ruby?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877).

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Installing Ruby | Getting a current Ruby and the gems the examples need on macOS, Windows or Linux |
| Static pages | An HTTP request with HTTParty and the response body handed to Nokogiri |
| Parsing | CSS selectors used to pull titles, prices and links out of the document |
| Dynamic pages | Selenium WebDriver driving a real browser for content that JavaScript builds |
| Pagination | A loop that follows page links until the listing runs out |
| Exporting | Collected rows written to a CSV file with Ruby's standard library |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which gems do I need?

`httparty` for requests and `nokogiri` for parsing cover static pages. Add `selenium-webdriver` and a browser driver for dynamic ones. Everything else used here — `csv` included — ships with Ruby's standard library.

### Nokogiri or Selenium — which should I reach for?

Start with Nokogiri. If the values you want are present in the HTML the server returns, a browser adds seconds and memory for nothing. Switch to Selenium only when the page is empty without JavaScript, which the first request will tell you immediately.

### How do I handle pagination?

Follow the next-page link until it stops appearing, or build the page URLs yourself when they follow a predictable pattern. The dynamic-pages section does the latter, requesting each page in turn and appending the rows to one collection.

### Can I use a proxy from Ruby?

Yes — HTTParty takes `http_proxyaddr`, `http_proxyport`, `http_proxyuser` and `http_proxypass`, and Selenium accepts proxy settings through browser options. See [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877) for the credentials these expect.

### What if the page blocks my requests?

Slow down first — most limits are about rate rather than identity. Beyond that, rotate the address the requests come from, or hand the fetching to [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877), which manages rendering, retries and IP selection and returns finished HTML.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877)
- [Web scraping with Ruby](https://oxylabs.io/blog/web-scraping-with-ruby?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877) — the full write-up
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877) and the [proxies documentation](https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=webscraping-with-ruby&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
