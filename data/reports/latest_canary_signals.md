# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T03:52:27.937077+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0995` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `-0.149` n `240`; crypto_major avg `-0.1746` n `8`; equity avg `-0.0017` n `198`; fx avg `-0.0021` n `6`; index avg `-0.0075` n `27`; metal avg `0.0004` n `21`; unknown avg `0.8837` n `1376`
- 1h: commodity avg `0.0013` n `13`; crypto_alt avg `-0.1781` n `240`; crypto_major avg `-0.3356` n `8`; equity avg `-0.024` n `198`; fx avg `0.0003` n `6`; index avg `-0.0091` n `27`; metal avg `-0.0067` n `21`; unknown avg `-0.3196` n `1350`
- 4h: commodity avg `-0.0543` n `13`; crypto_alt avg `-0.1472` n `240`; crypto_major avg `-1.1109` n `8`; equity avg `-0.1379` n `198`; fx avg `0.0191` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0531` n `21`; unknown avg `2.4608` n `1316`
- 24h: commodity avg `0.0776` n `13`; crypto_alt avg `0.0504` n `240`; crypto_major avg `-0.6921` n `8`; equity avg `-0.258` n `198`; fx avg `0.0207` n `6`; index avg `-0.0427` n `27`; metal avg `0.0532` n `21`; unknown avg `10.4235` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
