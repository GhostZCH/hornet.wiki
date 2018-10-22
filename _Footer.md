与nginx关联

local res = ngx_capture("/hornet-get/")

if res == HTTP_OK then
    -- send to client
else
    local res = ngx_capture("/upstream/")
    -- send to client
  
    res = ngx_capture("/hornet-post/")
    ...
end

