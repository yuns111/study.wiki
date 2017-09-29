http 통신에서 gson을 이용하여 long타입을 date로 받을때 문제가 생겼다.

**9월 29, 2017 11:56:54 오전 org.springframework.web.servlet.mvc.support.DefaultHandlerExceptionResolver handleHttpMessageNotReadable**

**경고: Failed to read HTTP message: org.springframework.http.converter.HttpMessageNotReadableException: JSON parse error: 1506577658599; nested exception is com.google.gson.JsonSyntaxException: 1506577658599**

위의 오류로 인해 데이터가 받아지지 않는 오류였다.

그래서 Gson이 제공하는 라이브러리중 JsonSerializer<T>, JsonDeSerializer<T> 인터페이스를 구현해서 사용해보았다.

	public class DateSerializer implements JsonSerializer<Date> {

		@Override
		public JsonElement serialize(Date date, Type type, JsonSerializationContext jsonSerializationContext) {
	
			FastDateFormat fastDateFormat = FastDateFormat.getInstance("YYYY-MM-dd HH:mm:ss");
	
			return jsonSerializationContext.serialize(fastDateFormat.format(date));
		}
	}

	public class DateDeserializer implements JsonDeserializer<Date> {
	
		@Override
		public Date deserialize(JsonElement jsonElement, Type type, JsonDeserializationContext jsonDeserializationContext) throws JsonParseException {
	
			return new Date(jsonElement.getAsLong());
		}
	}

date와 long 변환을 해줄 수 있도록 구현해주고 실제 객체와 json형식이 바인딩 되는 부분에서는

@JsonAdapter(DateDeserializer.class) , @JsonAdapter(DateSerializer.class) 와 같이 필요한 부분에 애노테이션을 달아주면 된다.