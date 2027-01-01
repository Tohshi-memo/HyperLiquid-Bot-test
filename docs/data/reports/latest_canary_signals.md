# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T22:37:52.003948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.1331` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.78` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `2.4586` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.4436` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.0774` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1049` n `13`; crypto_alt avg `-0.2721` n `240`; crypto_major avg `-0.2564` n `8`; equity avg `-0.0481` n `212`; fx avg `-0.0008` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0021` n `21`; unknown avg `0.1319` n `1519`
- 1h: commodity avg `0.2076` n `13`; crypto_alt avg `-0.5564` n `240`; crypto_major avg `-0.5792` n `8`; equity avg `-0.0269` n `212`; fx avg `-0.0208` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0077` n `21`; unknown avg `0.0115` n `1455`
- 4h: commodity avg `0.6191` n `13`; crypto_alt avg `-2.2142` n `240`; crypto_major avg `-2.514` n `8`; equity avg `-0.4366` n `212`; fx avg `-0.0229` n `6`; index avg `-0.0554` n `27`; metal avg `-0.0704` n `21`; unknown avg `0.6948` n `1241`
- 24h: commodity avg `0.6672` n `13`; crypto_alt avg `-0.9615` n `240`; crypto_major avg `-1.9511` n `8`; equity avg `-0.2829` n `212`; fx avg `0.0101` n `6`; index avg `-0.0406` n `27`; metal avg `-0.0966` n `21`; unknown avg `0.55` n `1082`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
