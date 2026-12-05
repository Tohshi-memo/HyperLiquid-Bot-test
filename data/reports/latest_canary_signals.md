# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T16:07:38.441595+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.081` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.0638` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.0485` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.5233` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.24` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `-1.5715` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5357` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0008` n `13`; crypto_alt avg `-0.2309` n `240`; crypto_major avg `-0.3988` n `8`; equity avg `-0.0995` n `169`; fx avg `0.0015` n `6`; index avg `-0.0036` n `27`; metal avg `0.001` n `21`; unknown avg `-0.7374` n `1239`
- 1h: commodity avg `-0.0211` n `13`; crypto_alt avg `-1.1145` n `240`; crypto_major avg `-1.5729` n `8`; equity avg `-0.4084` n `169`; fx avg `0.0167` n `6`; index avg `-0.0372` n `27`; metal avg `-0.0014` n `21`; unknown avg `41.296` n `1231`
- 4h: commodity avg `-0.0322` n `13`; crypto_alt avg `-2.599` n `240`; crypto_major avg `-3.096` n `8`; equity avg `-0.5727` n `169`; fx avg `0.0169` n `6`; index avg `-0.0475` n `27`; metal avg `-0.015` n `21`; unknown avg `322.7915` n `1239`
- 24h: commodity avg `-0.0232` n `13`; crypto_alt avg `-12.9608` n `240`; crypto_major avg `-14.3407` n `8`; equity avg `-1.8642` n `169`; fx avg `-0.0298` n `6`; index avg `-0.1967` n `27`; metal avg `0.0208` n `21`; unknown avg `187.5017` n `1067`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
