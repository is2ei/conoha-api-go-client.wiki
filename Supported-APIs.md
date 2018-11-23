[ConoHa API Index](https://www.conoha.jp/docs/)

## Identity API v2.0

- [バージョン情報取得](https://www.conoha.jp/docs/identity-get_version_list.html) 
  - [x] lib `IdentityApiVersions`
  - [x] CLI `$ conoha identity versions`
- [バージョン情報詳細取得](https://www.conoha.jp/docs/identity-get_version_detail.html) 
  - [x] lib `IdentityApiVersion`
  - [x] CLI `$ conoha identity version`
- [トークン発行](https://www.conoha.jp/docs/identity-post_tokens.html) 
  - [x] lib `IdentityToken`
  - [x] CLI `$ conoha token`

## Account(Billing) API v1

- [バージョン情報取得](https://www.conoha.jp/docs/account-get_version_list.html)
  - [x] lib `AccountApiVersions` 
  - [x] CLI `$ conoha account versions`
- [ ] [バージョン情報詳細取得](https://www.conoha.jp/docs/account-get_version_detail.html) `$ conoha account version`
- [ ] [アイテム一覧の取得](https://www.conoha.jp/docs/account-order-item-list.html) `$ conoha account items`
- [ ] [アイテム詳細取得(アイテム指定)](https://www.conoha.jp/docs/account-order-item-detail-specified.html) `$ conoha account item`
- [ ] [入金履歴取得](https://www.conoha.jp/docs/account-payment-histories.html) `$ conoha account payment-history`
- [ ] [入金サマリー取得](https://www.conoha.jp/docs/account-payment-summary.html) `$ conoha account payment-summary`
- [ ] [請求データ一覧取得](https://www.conoha.jp/docs/account-billing-invoices-list.html) `$ conoha account invoices`
- [ ] [請求データ明細取得(アイテム指定)](https://www.conoha.jp/docs/account-billing-invoices-detail-specified.html) `$ conoha account invoice`
- [ ] [告知一覧取得](https://www.conoha.jp/docs/account-informations-list.html) `$ conoha account notifications`
- [ ] [告知詳細取得(アイテム指定)](https://www.conoha.jp/docs/account-informations-detail-specified.html)  `$ conoha account notification`
- [ ] [告知既読・未読変更](https://www.conoha.jp/docs/account-informations-marking.html) 
- [ ] [Object Storage 利用状況グラフ(リクエスト数)](https://www.conoha.jp/docs/account-get_objectstorage_request_rrd.html) 
- [ ] [Object Storage 利用状況グラフ(使用容量数)](https://www.conoha.jp/docs/account-get_objectstorage_size_rrd.html)

## Compute API v2

- [バージョン情報取得](https://www.conoha.jp/docs/compute-get_version_list.html) 
  - [x] lib `ComputeVersions`
  - [x] CLI `$ conoha compute versions`
- [バージョン情報詳細取得](https://www.conoha.jp/docs/compute-get_version_detail.html) 
  - [x] lib `ComputeVersion`
  - [x] CLI `$ conoha compute version`
- [ ] [VMプラン一覧取得](https://www.conoha.jp/docs/compute-get_flavors_list.html) `$ conoha compute flavors`
- [VMプラン詳細取得](https://www.conoha.jp/docs/compute-get_flavors_detail.html)
  - [x] lib `ComputeFlavorsDetail`
  - [ ] CLI
- [VMプラン詳細取得(アイテム指定)](https://www.conoha.jp/docs/compute-get_flavors_detail_specified.html)
  - [x] lib `ComputeFlavor`
  - [ ] CLI
- [ ] [VM一覧取得](https://www.conoha.jp/docs/compute-get_vms_list.html) `$ conoha compute servers`
- [ ] [VM一覧詳細取得](https://www.conoha.jp/docs/compute-get_vms_detail.html) `$ conoha compute servers-detail`
- [ ] [VM詳細取得（アイテム指定)](https://www.conoha.jp/docs/compute-get_vms_detail_specified.html)
- [ ] [VM追加](https://www.conoha.jp/docs/compute-create_vm.html) `$ conoha compute server add`
- [ ] [VM削除](https://www.conoha.jp/docs/compute-delete_vm.html) `$ conoha compute server delete`
- [ ] [VM起動](https://www.conoha.jp/docs/compute-power_on_vm.html)
  - [ ] lib `StartComputeServer`
  - [ ] CLI
- [VM再起動](https://www.conoha.jp/docs/compute-reboot_vm.html)
  - [x] lib `RebootComputeServer`
  - [ ] CLI
- [ ] [VM強制停止](https://www.conoha.jp/docs/compute-stop_forcibly_vm.html)
  - [x] lib `ForceShutdownServer`
  - [ ] CLI
- [ ] [VM通常停止](https://www.conoha.jp/docs/compute-stop_cleanly_vm.html)
  - [x] lib `StopComputeServer`
  - [ ] CLI
- [ ] [OS再インストール](https://www.conoha.jp/docs/compute-re_install.html)
- [ ] [VMリサイズ](https://www.conoha.jp/docs/compute-vm_resize.html)
- [ ] [VMリサイズ（confirm）](https://www.conoha.jp/docs/compute-vm_resize_confirm.html)
- [ ] [VMリサイズ（revert）](https://www.conoha.jp/docs/compute-vm_resize_revert.html)
- [ ] [VNCコンソール](https://www.conoha.jp/docs/compute-vnc_console.html)
- [ ] [ローカルディスクのイメージ保存](https://www.conoha.jp/docs/compute-create_image.html)
- [ ] [ストレージコントローラー変更](https://www.conoha.jp/docs/compute-hw_disk_bus.html)
- [ ] [ネットワークアダプタ変更](https://www.conoha.jp/docs/compute-hw_vif_model.html)
- [ ] [ビデオデバイスの変更](https://www.conoha.jp/docs/compute-hw_video_model.html)
- [ ] [コンソールのキーマップ変更](https://www.conoha.jp/docs/compute-vnc_key_map.html)
- [ ] [WebSocket(novaconsole)用のAP](https://www.conoha.jp/docs/compute-web_serial_console.html)
- [ ] [WebSocket(httpconsole)用のAPI](https://www.conoha.jp/docs/compute-web_http_serial_console.html)
- [ ] [ISOイメージの挿入（mount）](https://www.conoha.jp/docs/compute-insert_iso_image.html)
- [ ] [ISOイメージの排出（unmount）](https://www.conoha.jp/docs/compute-eject_iso_image.html)
- [ ] [セキュリティグループのサーバへの割り当て状態表示](https://www.conoha.jp/docs/compute-get_secgroups_status.html)
- [ ] [キーペア一覧取得](https://www.conoha.jp/docs/compute-get_keypairs.html) `$ conoha compute keypairs`
- [ ] [キーペア詳細取得(アイテム指定)](https://www.conoha.jp/docs/compute-get_keypairs_detail_specified.html)
- [ ] [キーペア追加](https://www.conoha.jp/docs/compute-add_keypair.html)
- [ ] [キーペア削除](https://www.conoha.jp/docs/compute-delete_keypair.html)
- [ ] [イメージ一覧取得(nova)](https://www.conoha.jp/docs/compute-get_images_list.html) `$ conoha compute images`
- [ ] [イメージ詳細取得](https://www.conoha.jp/docs/compute-get_images_detail.html)
- [ ] [イメージ詳細取得(アイテム指定)(nova)](https://www.conoha.jp/docs/compute-get_images_detail_specified.html)
- [ ] [アタッチ済みボリューム一覧](https://www.conoha.jp/docs/compute-get_volume_attachments.html)
- [ ] [アタッチ済みボリューム取得（アイテム指定)](https://www.conoha.jp/docs/compute-get_volume_attachment_specified.html)
- [ ] [ボリュームアタッチ](https://www.conoha.jp/docs/compute-attach_volume.html)
- [ ] [ボリュームデタッチ](https://www.conoha.jp/docs/compute-dettach_volume.html)
- [ ] [アタッチ済みポート一覧取得](https://www.conoha.jp/docs/compute-get_attached_ports_list.html)
- [ ] [アタッチ済みポート取得（アイテム指定)](https://www.conoha.jp/docs/)
- [ ] [ポートアタッチ](https://www.conoha.jp/docs/compute-attach_port.html)
- [ ] [ポートデタッチ](https://www.conoha.jp/docs/compute-dettach_port.html)
- [ ] [VMメタデータの更新（ネームタグの変更）](https://www.conoha.jp/docs/compute-update_metadata.html)
- [ ] [VMメタデータ取得](https://www.conoha.jp/docs/compute-get_server_metadata.html)
- [ ] [VMに紐づくアドレス一覧](https://www.conoha.jp/docs/compute-get_server_addresses.html)
- [ ] [VMに紐づくアドレス一覧(ネットワーク指定)](https://www.conoha.jp/docs/compute-get_server_addresses_by_network.html)
- [ ] [VPS利用状況グラフ（CPU使用時間）](https://www.conoha.jp/docs/compute-get_cpu_utilization_graph.html)
- [ ] [VPS利用状況グラフ（インターフェイストラフィック）](https://www.conoha.jp/docs/compute-get_interface_traffic_graph.html)
- [ ] [VPS利用状況グラフ（ディスクIO）](https://www.conoha.jp/docs/compute-get_disk_io_graph.html)
- [ ] [バックアップ一覧取得](https://www.conoha.jp/docs/backup-get_backup_list.html)
- [ ] [バックアップ一覧取得(backup id 指定)](https://www.conoha.jp/docs/backup-get_backup_list_detailed.html)
- [ ] [バックアップの申し込み](https://www.conoha.jp/docs/backup-start_backup.html)
- [ ] [バックアップの解約](https://www.conoha.jp/docs/backup-end_backup.html)
- [ ] [ブートディスクバックアップのリストア](https://www.conoha.jp/docs/backup-restore_backup.html)
- [ ] [ブート・追加ディスクバックアップのイメージ保存](https://www.conoha.jp/docs/backup-backup_to_image_object.html)
- [ ] [ISOイメージの一覧](https://www.conoha.jp/docs/compute-iso-list-show.html) `$ conoha compute iso-list`
- [ ] [ISOイメージダウンロード](https://www.conoha.jp/docs/compute-iso-download-add.html)

## Block Storage API v2

- [ ] [バージョン情報取得](https://www.conoha.jp/docs/cinder-get_version_list.html)
- [ ] [バージョン情報詳細取得](https://www.conoha.jp/docs/cinder-get_version_detail.html)
- [ ] [ボリュームタイプ一覧取得](https://www.conoha.jp/docs/cinder-get_volume_types_list.html)
- [ ] [ボリュームタイプ取得（アイテム指定)](https://www.conoha.jp/docs/cinder-get_volume_type_specified.html)
- [ ] [ボリューム一覧取得](https://www.conoha.jp/docs/cinder-get_volumes_list.html)
- [ ] [ボリューム詳細取得](https://www.conoha.jp/docs/cinder-get_volumes_detail.html)
- [ ] [ボリューム詳細取得（アイテム指定)](https://www.conoha.jp/docs/cinder-get_volume_detail_specified.html)
- [ ] [ボリューム作成](https://www.conoha.jp/docs/cinder-create_volume.html)
- [ ] [ボリューム作成（ソースボリューム指定）](https://www.conoha.jp/docs/cinder-create_volume_specified.html)
- [ ] [ボリューム削除](https://www.conoha.jp/docs/cinder-delete_volume.html)
- [ ] [ブロックディスクのイメージ保存](https://www.conoha.jp/docs/cinder-save_volume.html)

## Image API v2

- [ ] [バージョン情報取得](https://www.conoha.jp/docs/image-get_version_list.html) `$ conoha image versions`
- [ ] [イメージ一覧取得(Glance)](https://www.conoha.jp/docs/image-get_images_list.html)
- [ ] [イメージ詳細取得(アイテム指定)(glance)](https://www.conoha.jp/docs/image-get_images_detail_specified.html)
- [ ] [イメージコンテナのスキーマ情報取得](https://www.conoha.jp/docs/image-get_schemas_images_list.html)
- [ ] [イメージのスキーマ情報取得](https://www.conoha.jp/docs/image-get_schemas_image_list.html)
- [ ] [イメージメンバーコンテナのスキーマ情報取得](https://www.conoha.jp/docs/image-get_schemas_members_list.html)
- [ ] [イメージメンバーのスキーマ情報取得](https://www.conoha.jp/docs/image-get_schemas_member_list.html)
- [ ] [イメージメンバー一覧取得](https://www.conoha.jp/docs/image-get_members_list.html)
- [ ] [イメージ削除](https://www.conoha.jp/docs/image-remove_image.html)
- [ ] [イメージ保存容量制限](https://www.conoha.jp/docs/image-set_quota.html)
- [ ] [イメージ保存容量制限情報取得](https://www.conoha.jp/docs/image-get_quota.html)

## Network API v2.0

- [ ] [バージョン情報取得](https://www.conoha.jp/docs/neutron-get_version_list.html) `$ conoha network versions`
- [ ] [バージョン情報詳細取得](https://www.conoha.jp/docs/neutron-get_version_detail.html) `$ conoha network version`
- [ ] [ネットワーク一覧取得](https://www.conoha.jp/docs/neutron-get_networks_list.html)
- [ ] [ネットワーク詳細取得](https://www.conoha.jp/docs/neutron-get_networks_detail_specified.html)
- [ ] [ネットワーク追加(ローカルネット用)](https://www.conoha.jp/docs/neutron-add_network.html)
- [ ] [ネットワーク削除](https://www.conoha.jp/docs/neutron-remove_network.html)
- [ ] [ポート一覧取得](https://www.conoha.jp/docs/neutron-get_ports_list.html)
- [ ] [ポート詳細取得](https://www.conoha.jp/docs/neutron-get_ports_detail_specified.html)
- [ ] [ポート追加](https://www.conoha.jp/docs/neutron-add_port.html)
- [ ] [ポート更新](https://www.conoha.jp/docs/neutron-update_port.html)
- [ ] [ポート削除](https://www.conoha.jp/docs/neutron-remove_port.html)
- [ ] [サブネット一覧取得](https://www.conoha.jp/docs/neutron-get_subnets_list.html)
- [ ] [サブネット詳細取得](https://www.conoha.jp/docs/neutron-get_subnets_detail_specified.html)
- [ ] [サブネットの払い出し(ローカルネット用)](https://www.conoha.jp/docs/neutron-add_subnet.html)
- [ ] [サブネットの払い出し(追加IP用)](https://www.conoha.jp/docs/neutron-add_subnet_for_addip.html)
- [ ] [サブネットの払い出し(LB用)](https://www.conoha.jp/docs/neutron-add_subnet_for_lb.html)
- [ ] [サブネットの削除](https://www.conoha.jp/docs/neutron-remove_subnet.html)
- [ ] [POOL一覧取得](https://www.conoha.jp/docs/neutron-get_pools_list.html)
- [ ] [POOL詳細取得](https://www.conoha.jp/docs/neutron-get_pools_detail_specified.html)
- [ ] [POOL追加（バランシング指定）](https://www.conoha.jp/docs/neutron-add_pool.html)
- [ ] [POOL更新(バランシング方式の変更)](https://www.conoha.jp/docs/neutron-change_balancer_type.html)
- [ ] [POOL削除](https://www.conoha.jp/docs/neutron-delete_pool.html)
- [ ] [VIP一覧取得](https://www.conoha.jp/docs/neutron-get_vips_list.html)
- [ ] [VIP詳細取得](https://www.conoha.jp/docs/neutron-get_vips_detail_specified.html)
- [ ] [VIP作成](https://www.conoha.jp/docs/neutron-create_vip.html)
- [ ] [VIP削除](https://www.conoha.jp/docs/neutron-remove_vip.html)
- [ ] [REAL（member）一覧取得](https://www.conoha.jp/docs/neutron-get_members_list.html)
- [ ] [REAL（member）詳細取得](https://www.conoha.jp/docs/neutron-get_members_detail_specified.html)
- [ ] [REAL（member）追加](https://www.conoha.jp/docs/neutron-add_member.html)
- [ ] [REAL(member)更新](https://www.conoha.jp/docs/neutron-update_member.html)
- [ ] [REAL(member)削除](https://www.conoha.jp/docs/neutron-remove_member.html)
- [ ] [ヘルスモニタ一覧取得](https://www.conoha.jp/docs/neutron-get_healthmonitors_list.html)
- [ ] [ヘルスモニタ詳細取得](https://www.conoha.jp/docs/neutron-get_healthmonitors_detail_specified.html)
- [ ] [ヘルスモニタ作成](https://www.conoha.jp/docs/neutron-create_health_monitor.html)
- [ ] [ヘルスモニタ変更](https://www.conoha.jp/docs/neutron-change_health_monitor.html)
- [ ] [ヘルスモニタ削除](https://www.conoha.jp/docs/neutron-delete_health_monitor.html)
- [ ] [ヘルスモニタの関連付け](https://www.conoha.jp/docs/neutron-set_health_monitor_on_pool.html)
- [ ] [ヘルスモニタの関連付け解除](https://www.conoha.jp/docs/neutron-deallocate_health_monitor.html)
- [ ] [セキュリティグループ一覧取得](https://www.conoha.jp/docs/neutron-get_secgroups_list.html)
- [ ] [セキュリティグループ詳細取得](https://www.conoha.jp/docs/neutron-get_secgroups_detail_specified.html)
- [ ] [セキュリティグループ作成](https://www.conoha.jp/docs/neutron-create_secgroup.html)
- [ ] [セキュリティグループ更新](https://www.conoha.jp/docs/neutron-update_secgroup.html)
- [ ] [セキュリティグループ削除](https://www.conoha.jp/docs/neutron-delete_secgroup.html)
- [ ] [セキュリティグループ ルール一覧取得](https://www.conoha.jp/docs/neutron-get_rules_on_secgroup.html)
- [ ] [セキュリティグループ ルール詳細取得](https://www.conoha.jp/docs/neutron-get_rules_detail_specified.html)
- [ ] [セキュリティグループ ルール作成](https://www.conoha.jp/docs/neutron-create_rule_on_secgroup.html)
- [ ] [セキュリティグループ ルール削除](https://www.conoha.jp/docs/neutron-delete_rule_on_secgroup.html)

## ObjectStorage API v1

- [ ] [アカウント情報取得](https://www.conoha.jp/docs/swift-show_account_details_and_list_containers.html)
- [ ] [アカウントクォータ設定](https://www.conoha.jp/docs/swift-set_account_quota.html)
- [ ] [コンテナ情報取得](https://www.conoha.jp/docs/swift-show_container_details_and_list_objects.html)
- [ ] [コンテナ作成](https://www.conoha.jp/docs/swift-create_container.html)
- [ ] [コンテナ削除](https://www.conoha.jp/docs/swift-delete_container.html)
- [ ] [オブジェクト情報取得](https://www.conoha.jp/docs/swift-get_object_content_and_metadata.html)
- [ ] [オブジェクトアップロード](https://www.conoha.jp/docs/swift-object_upload.html)
- [ ] [オブジェクトダウンロード](https://www.conoha.jp/docs/swift-object_download.html)
- [ ] [オブジェクト複製](https://www.conoha.jp/docs/swift-copy_object.html)
- [ ] [オブジェクト削除](https://www.conoha.jp/docs/swift-delete_object.html)
- [ ] [dynamic large objects](https://www.conoha.jp/docs/swift-dlo.html)
- [ ] [static Large Object](https://www.conoha.jp/docs/swift-slo.html)
- [ ] [object versioning](https://www.conoha.jp/docs/swift-object-versioning.html)
- [ ] [schedule objects for deletion](https://www.conoha.jp/docs/swift-schedule_objects_for_deletion.html)
- [ ] [temporary url middleware](https://www.conoha.jp/docs/swift-temporary_url_middleware.html)
- [ ] [web publishing](https://www.conoha.jp/docs/swift-web_publishing.html)

## Database API v1

- [ ] [バージョン情報取得](https://www.conoha.jp/docs/paas-database-get-version-list.html) `$ conoha database versions`
- [ ] [バージョン情報詳細取得](https://www.conoha.jp/docs/paas-database-get-version-detail.html) `$ conoha database version`
- [ ] [サービス作成](https://www.conoha.jp/docs/paas-database-create-database-service.html)
- [ ] [サービス一覧取得](https://www.conoha.jp/docs/paas-database-list-database-service.html)
- [ ] [サービス情報取得](https://www.conoha.jp/docs/paas-database-get-database-service.html)
- [ ] [サービス更新](https://www.conoha.jp/docs/paas-database-update-database-service.html)
- [ ] [サービス削除](https://www.conoha.jp/docs/paas-database-delete-database-service.html)
- [ ] [サービスメタデータ更新](https://www.conoha.jp/docs/paas-database-update-database-service-metadata.html)
- [ ] [データベース上限値取得](https://www.conoha.jp/docs/paas-database-get-database-quotas.html)
- [ ] [データベース上限値変更](https://www.conoha.jp/docs/paas-database-update-database-quotas.html)
- [ ] [バックアップ有効無効](https://www.conoha.jp/docs/paas-database-create-database-backup.html) 
- [ ] [データベース作成](https://www.conoha.jp/docs/paas-database-create-database.html)
- [ ] [データベース一覧取得](https://www.conoha.jp/docs/paas-database-list-database.html)
- [ ] [データベース情報取得](https://www.conoha.jp/docs/paas-database-get-database.html)
- [ ] [データベース更新](https://www.conoha.jp/docs/paas-database-update-database.html)
- [ ] [データベース削除](https://www.conoha.jp/docs/paas-database-delete-databases.html)
- [ ] [データベース権限作成](https://www.conoha.jp/docs/paas-database-create-grant.html)
- [ ] [データベース権限一覧取得](https://www.conoha.jp/docs/paas-database-list-grant.html) 
- [ ] [データベース権限削除](https://www.conoha.jp/docs/paas-database-delete-grant.html)
- [ ] [バックアップ一覧](https://www.conoha.jp/docs/paas-database-list-database-backup.html)
- [ ] [リストア](https://www.conoha.jp/docs/paas-database-restore-database-backup.html)
- [ ] [アカウント作成](https://www.conoha.jp/docs/paas-database-create-database-account.html)
- [ ] [アカウント一覧取得](https://www.conoha.jp/docs/paas-database-list-database-account.html)
- [ ] [アカウント情報取得](https://www.conoha.jp/docs/paas-database-get-database-account.html)
- [ ] [アカウント更新](https://www.conoha.jp/docs/paas-database-update-database-account.html)
- [ ] [アカウント削除](https://www.conoha.jp/docs/paas-database-delete-database-account.html)

## DNS API v1.0

- [ ] [バージョン情報取得](https://www.conoha.jp/docs/paas-dns-get-version-list.html) `$ conoha dns versions`
- [ ] [ドメインホスティング情報表示](https://www.conoha.jp/docs/paas-dns-get-servers-hosting-a-domain.html)
- [ ] [ドメイン一覧表示](https://www.conoha.jp/docs/paas-dns-create-domain.html)
- [ ] [ドメイン作成](https://www.conoha.jp/docs/paas-dns-create-domain.html)
- [ ] [ドメイン削除](https://www.conoha.jp/docs/paas-dns-delete-a-domain.html)
- [ ] [ドメイン情報表示](https://www.conoha.jp/docs/paas-dns-get-a-domain.html)
- [ ] [ドメイン更新](https://www.conoha.jp/docs/paas-dns-update-a-domain.html)
- [ ] [レコード一覧取得](https://www.conoha.jp/docs/paas-dns-list-records-in-a-domain.html)
- [ ] [レコード作成](https://www.conoha.jp/docs/paas-dns-create-record.html)
- [ ] [レコード削除](https://www.conoha.jp/docs/paas-dns-delete-a-record.html)
- [ ] [レコード情報表示](https://www.conoha.jp/docs/paas-dns-get-a-record.html)
- [ ] [レコード更新](https://www.conoha.jp/docs/paas-dns-update-a-record.html)
- [ ] [ゾーンファイルインポート](https://www.conoha.jp/docs/paas-dns-import-zone.html)
- [ ] [ゾーンファイルエクスポート](https://www.conoha.jp/docs/paas-dns-export-zone.html)

## Mail API v1.0

- [ ] [バージョン情報取得](https://www.conoha.jp/docs/paas-mail-get-version-list.html) `$ conoha mail versions`
- [ ] [バージョン情報詳細取得](https://www.conoha.jp/docs/paas-mail-get-version-detail.html) `$ conoha mail version`
- [ ] [サービス作成](https://www.conoha.jp/docs/paas-mail-create-mail-service.html)
- [ ] [サービス一覧取得](https://www.conoha.jp/docs/paas-mail-list-mail-service.html)
- [ ] [サービス情報取得](https://www.conoha.jp/docs/paas-mail-get-service.html)
- [ ] [サービス更新](https://www.conoha.jp/docs/paas-mail-update-mail-service.html)
- [ ] [バックアップ(有効/無効)](https://www.conoha.jp/docs/paas-mail-create-backup.html)
- [ ] [サービス削除](https://www.conoha.jp/docs/paas-mail-delete-mail-service.html)
- [ ] [サービスメタデータ更新](https://www.conoha.jp/docs/paas-mail-update-mail-service-metadata.html)
- [ ] [メール上限値取得](https://www.conoha.jp/docs/paas-mail-get-email-quotas.html)
- [ ] [メール上限値変更](https://www.conoha.jp/docs/paas-mail-update-email-quotas.html)
- [ ] [ドメイン作成](https://www.conoha.jp/docs/paas-mail-create-domain.html)
- [ ] [ドメイン一覧取得](https://www.conoha.jp/docs/paas-mail-list-domain.html)
- [ ] [ドメイン削除](https://www.conoha.jp/docs/paas-mail-delete-domain.html)
- [ ] [ドメインの個別IP割り当て情報取得](https://www.conoha.jp/docs/paas-mail-get-dedicated-ip.html)
- [ ] [ドメインの個別IP割り当て（登録/解除）](https://www.conoha.jp/docs/paas-mail-create-dedicated-ip.html)
- [ ] [DKIM情報取得](https://www.conoha.jp/docs/paas-mail-get-dkim.html)
- [ ] [DKIM設定（有効/無効）](https://www.conoha.jp/docs/paas-mail-create-dkim.html)
- [ ] [メールアドレス作成](https://www.conoha.jp/docs/paas-mail-create-email.html)
- [ ] [メールアドレス一覧取得](https://www.conoha.jp/docs/paas-mail-list-email-domains.html)
- [ ] [メールアドレス情報取得](https://www.conoha.jp/docs/paas-mail-get-email.html) 
- [ ] [メールアドレス削除](https://www.conoha.jp/docs/paas-mail-delete-email.html)
- [ ] [メールアドレスパスワード変更](https://www.conoha.jp/docs/paas-mail-update-email-password.html)
- [ ] [迷惑メールフィルタ（有効/無効）](https://www.conoha.jp/docs/paas-mail-create-email-spam-filter.html)
- [ ] [メール転送設定変更](https://www.conoha.jp/docs/paas-mail-create-email-forwarding-copy.html)
- [ ] [メッセージ一覧取得](https://www.conoha.jp/docs/paas-mail-list-messages.html)
- [ ] [メッセージ取得](https://www.conoha.jp/docs/paas-mail-get-messages.html)
- [ ] [メッセージ添付ファイル取得](https://www.conoha.jp/docs/paas-mail-get-messages-attachments.html)
- [ ] [メッセージ削除](https://www.conoha.jp/docs/paas-mail-delete-messages.html)
- [ ] [自動実行作成](https://www.conoha.jp/docs/paas-mail-create-email-webhook.html)
- [ ] [自動実行情報取得](https://www.conoha.jp/docs/paas-mail-list-email-filter.html)
- [ ] [自動実行更新](https://www.conoha.jp/docs/paas-mail-update-email-filter.html)
- [ ] [自動実行削除](https://www.conoha.jp/docs/paas-mail-delete-email-filter.html)
- [ ] [迷惑メールフィルタ許可一覧取得](https://www.conoha.jp/docs/paas-mail-list-email-whitelist.html)
- [ ] [迷惑メールフィルタ許可リスト更新](https://www.conoha.jp/docs/paas-mail-update-email-whitelist.html)
- [ ] [迷惑メールフィルタ拒否一覧取得](https://www.conoha.jp/docs/paas-mail-list-email-blacklist.html)
- [ ] [迷惑メールフィルタ拒否リスト更新](https://www.conoha.jp/docs/paas-mail-update-email-blacklist.html)
- [ ] [メール転送追加](https://www.conoha.jp/docs/paas-mail-create-email-forwarding.html)
- [ ] [メール転送先一覧取得](https://www.conoha.jp/docs/paas-mail-list-email-forwarding.html)
- [ ] [メール転送情報取得](https://www.conoha.jp/docs/paas-mail-get-email-forwarding.html)
- [ ] [メール転送先変更](https://www.conoha.jp/docs/paas-mail-update-email-forwarding.html)
- [ ] [メール転送解除](https://www.conoha.jp/docs/paas-mail-delete-email-forwarding.html)
