source 'https://rubygems.org'

platforms :windows, :jruby do
  gem 'tzinfo'
  gem 'tzinfo-data'
end

gem 'jekyll', '~> 4.4.1'
gem 'faraday-retry'
gem 'wdm', '>= 0.1.0'

group :jekyll_plugins do
  gem 'jekyll-seo-tag'
  gem 'jekyll-github-metadata'
  gem 'jekyll-titles-from-headings'
end

# Used to be part of the standard lib, but not any more
# as of Ruby >3.4.0, so we need to add these manually:
gem 'bigdecimal'