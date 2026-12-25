# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T16:07:32.348189+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.9178` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.836` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5448` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0299` n `13`; crypto_alt avg `-0.026` n `240`; crypto_major avg `-0.0232` n `8`; equity avg `0.0247` n `198`; fx avg `0.0015` n `6`; index avg `0.0007` n `27`; metal avg `-0.0009` n `21`; unknown avg `-0.0857` n `1342`
- 1h: commodity avg `0.002` n `13`; crypto_alt avg `-0.1087` n `240`; crypto_major avg `-0.1061` n `8`; equity avg `0.0251` n `198`; fx avg `0.0099` n `6`; index avg `0.0016` n `27`; metal avg `0.0238` n `21`; unknown avg `1.9679` n `1344`
- 4h: commodity avg `0.0992` n `13`; crypto_alt avg `-1.6817` n `240`; crypto_major avg `-1.8839` n `8`; equity avg `-0.3391` n `198`; fx avg `-0.0036` n `6`; index avg `-0.0479` n `27`; metal avg `0.0339` n `21`; unknown avg `7.9252` n `1339`
- 24h: commodity avg `0.0749` n `13`; crypto_alt avg `-1.0433` n `240`; crypto_major avg `-0.579` n `8`; equity avg `-0.743` n `198`; fx avg `-0.0452` n `6`; index avg `-0.1245` n `27`; metal avg `0.0861` n `21`; unknown avg `10.0488` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
