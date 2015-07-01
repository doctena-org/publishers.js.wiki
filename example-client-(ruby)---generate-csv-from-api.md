The following script consumes the API to generate a CSV file with the headers:

```
id;type;formatted_name;formatted_address;international_phone_number;rating;url;job_titles;focuses;photos;insurances;geometry;status
```

To run the script you pass the api credentials as environment variables:

```
USERNAME=myusername PASSWORD=mypassword ruby generate_csv.rb > output.csv
```


```ruby
require 'json'
require 'csv'
require 'httparty'
require 'dotenv'

Dotenv.load

base_uri='https://practices.doxterapis.com/v1'
function = '/search'
auth = {basic_auth: {username:ENV['USERNAME'], password: ENV['PASSWORD']}}

header = %w(id type formatted_name formatted_address international_phone_number rating url job_titles focuses photos insurances geometry status)
h = CSV::Row.new(header,[],true)
t = CSV::Table.new([h])

next_sync_token = nil
next_page_token = nil

while next_sync_token.nil?
  parameter = "?"
  parameter += "page_token=#{next_page_token}" unless next_page_token.nil?
    
  response = HTTParty.get("#{base_uri}#{function}#{parameter}", auth)

  if response.code != 200
    $stderr.puts "response code is #{response.code} (not 200)"
    break
  end
  
  data = JSON.parse(response.body)

  next_sync_token = data['next_sync_token']
  next_page_token = data['next_page_token']

  if data['status'] != "OK"
    $stderr.puts "error status is not OK" 
    break
  end

  data['results'].each do  |datum|
    r = CSV::Row.new([],[],false)
    header.each do |key|
      if datum[key].is_a? Array
        r << datum[key].join(',')
      else
        r << datum[key]
      end
    end
    t << r
  end
end

$stderr.puts "next_sync_token: #{next_sync_token}"
puts t.to_csv(col_sep: ";")
```