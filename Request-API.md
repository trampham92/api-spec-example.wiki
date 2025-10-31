| Param        | Type        | Giải thích                     | Spec                                                                 | Required |
|--------------|-------------|---------------------------------|----------------------------------------------------------------------|----------|
| `userId`     | Number      | Mã người dùng                  | format: integer<br>minimum: 1<br>example: 1001                       | ✅       |
| `age`        | Number      | Tuổi                            | format: integer<br>minimum: 0<br>maximum: 120<br>example: 25         | ✅       |
| `lat`        | Number      | Vĩ độ                           | format: float<br>minimum: -90<br>maximum: 90<br>example: 10.762622   | ❌       |
| `lng`        | Number      | Kinh độ                         | format: float<br>minimum: -180<br>maximum: 180<br>example: 106.660172| ❌       |
| `userName`   | String      | Chuỗi ký tự                     | minLength: 2<br>maxLength: 50<br>example: "Ha Nguyen"                 | ✅       |
| `email`      | String      | Chuỗi ký tự                     | format: email<br>maxLength: 100<br>example: "ha.nguyen@gmail.com"     | ✅       |
| `street`     | String      | Đường                           | maxLength: 50<br>example: "363 Nguyễn Hữu Thọ"                       | ❌       |
| `city`       | String      | Thành phố                       | maxLength: 50<br>example: "Ho Chi Minh"                              | ❌       |
| `country`    | String      | Quốc gia                        | maxLength: 50<br>example: "Vietnam"                                  | ❌       |
| `isActive`   | Boolean     | Trạng thái hoạt động            | default: true<br>example: true                                        | ✅       |
| `roles`      | Array       | Danh sách vai trò của user      | items: {type: string, enum: [admin, editor, user, viewer]}<br>minItems: 1<br>maxItems: 3<br>example: ["admin", "editor"] | ✅       |
| `profile`    | Object      | Thông tin hồ sơ                 |                                                                      | ✅       |
| `profile.address` | Nested Object | Địa chỉ lồng trong profile   |                                                                      | ❌       |
| `joinedAt`   | Date        | Thời điểm tạo user              | format: date<br>example: "2025-10-13"                                  | ✅       |
| `status`     | Enum        | ACTIVE / INACTIVE / PENDING     | type: string<br>enum: [ACTIVE, INACTIVE, PENDING]<br>example: "ACTIVE" | ✅       |
| `gender`     | Enum        | male / female / other           | type: string<br>enum: [male, female, other]<br>example: "female"      | ✅       |
| `middleName` | Null        | Giá trị rỗng                    | type: string<br>maxLength: 50<br>nullable: true<br>example: null      | ❌       |
| `avatarFile` | Binary      | File ảnh đại diện mã hóa        | type: string<br>format: binary<br>maxlength: 5MB                      | ❌       |