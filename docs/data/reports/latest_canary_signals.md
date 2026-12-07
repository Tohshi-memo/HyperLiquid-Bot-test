# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T12:22:27.241304+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1958` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0281` n `13`; crypto_alt avg `-0.075` n `240`; crypto_major avg `0.0231` n `8`; equity avg `-0.2648` n `169`; fx avg `-0.0118` n `6`; index avg `-0.0337` n `27`; metal avg `-0.0273` n `21`; unknown avg `-0.0572` n `1258`
- 1h: commodity avg `-0.132` n `13`; crypto_alt avg `-0.2787` n `240`; crypto_major avg `-0.415` n `8`; equity avg `-0.4146` n `169`; fx avg `-0.0035` n `6`; index avg `-0.0436` n `27`; metal avg `-0.1402` n `21`; unknown avg `360.9932` n `1246`
- 4h: commodity avg `-0.3419` n `13`; crypto_alt avg `-0.7956` n `240`; crypto_major avg `-1.2505` n `8`; equity avg `-0.8774` n `169`; fx avg `0.0147` n `6`; index avg `-0.0547` n `27`; metal avg `-0.3509` n `21`; unknown avg `152.1408` n `1162`
- 24h: commodity avg `-0.1879` n `13`; crypto_alt avg `1.9035` n `240`; crypto_major avg `2.6487` n `8`; equity avg `-1.1821` n `169`; fx avg `-0.0523` n `6`; index avg `-0.0344` n `27`; metal avg `-0.2545` n `21`; unknown avg `156.9245` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1448`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1239`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
