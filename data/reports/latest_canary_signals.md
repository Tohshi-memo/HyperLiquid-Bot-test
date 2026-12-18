# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T00:52:47.671613+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0615` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-1.9699` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9405` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0527` n `13`; crypto_alt avg `0.1377` n `240`; crypto_major avg `0.0692` n `8`; equity avg `0.3122` n `170`; fx avg `-0.0069` n `6`; index avg `0.0468` n `27`; metal avg `0.0369` n `21`; unknown avg `-0.0188` n `1281`
- 1h: commodity avg `0.1014` n `13`; crypto_alt avg `1.0887` n `240`; crypto_major avg `0.8309` n `8`; equity avg `0.6153` n `170`; fx avg `-0.0377` n `6`; index avg `0.0619` n `27`; metal avg `0.0303` n `21`; unknown avg `1.3585` n `1245`
- 4h: commodity avg `0.002` n `13`; crypto_alt avg `-0.7663` n `240`; crypto_major avg `-2.0595` n `8`; equity avg `-1.0212` n `170`; fx avg `-0.0481` n `6`; index avg `-0.119` n `27`; metal avg `-0.0896` n `21`; unknown avg `0.594` n `1199`
- 24h: commodity avg `0.296` n `13`; crypto_alt avg `4.6493` n `240`; crypto_major avg `2.5253` n `8`; equity avg `3.5135` n `170`; fx avg `-0.135` n `6`; index avg `0.3753` n `27`; metal avg `0.5953` n `21`; unknown avg `287.1393` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1977`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1662`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1655`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
