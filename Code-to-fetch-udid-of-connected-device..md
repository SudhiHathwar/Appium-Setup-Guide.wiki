#!/usr/bin/ruby

device_name = ARGV[0]

def find_uuid(device_name)
  devices = `/usr/bin/instruments -s devices`
  device_list = devices.split("\n")
  device_list.each do |device|
    match_data = /(?<device_name>.*) \((?<os>.*)\) \[(?<uuid>.*)\]/.match(device)
    next if match_data.nil?
    next unless match_data[:device_name].eql? device_name
    return match_data[:uuid]
  end
end

puts find_udid(device_name)




Copy the above code in a file and save with .rb extension

To fetch udid, enter below command in terminal along with you device name

Command: ruby find_udid.rb 'iPhone 7'
